# Adding a Set Test

We've been verifying linearizability — a strong but expensive property. Let's
add a second test that verifies a weaker property in linear time: *every
element successfully added to a set must appear in the final read*.

## Test Design

Our operations will be:

```
{Type: "invoke", F: "add",  Value: 0}
{Type: "invoke", F: "add",  Value: 1}
...
{Type: "invoke", F: "read", Value: nil}   // final read
```

The test proceeds in two phases:

1. **Add phase** — workers concurrently add distinct integers to the set (with
   the nemesis running in the background).
2. **Final read** — nemesis stops, cluster heals, a single read is performed.

The checker verifies that every element with a confirmed `"ok"` add appears in
the final set. Lost elements indicate a bug.

## A New File

Let's keep things tidy and put the set test in its own file, `set.go`. Later
we'll move shared helpers to a `support.go` to avoid import cycles — but for
now, everything lives in the same package (`package main`) so no imports are
needed.

```go
// set.go
package main
```

## The SetClient

```go
// SetClient stores elements in a single etcd key as a JSON array.
type SetClient struct {
    key  string
    conn *clientv3.Client
}

func (sc *SetClient) Open(test *jepsen.Test, node string) (client.Client, error) {
    conn, err := clientv3.New(clientv3.Config{
        Endpoints:   []string{clientURL(node)},
        DialTimeout: 5 * time.Second,
    })
    if err != nil {
        return nil, err
    }
    return &SetClient{key: sc.key, conn: conn}, nil
}

// Setup initialises the key to an empty JSON array.
func (sc *SetClient) Setup(test *jepsen.Test) error {
    _, err := sc.conn.Put(context.Background(), sc.key, "[]")
    return err
}

func (sc *SetClient) Teardown(_ *jepsen.Test) error { return nil }

func (sc *SetClient) Close(_ *jepsen.Test) error {
    return sc.conn.Close()
}
```

### Invoke: Read

Reading the set is straightforward — deserialise the JSON array:

```go
func (sc *SetClient) Invoke(test *jepsen.Test, op jepsen.Op) jepsen.Op {
    ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
    defer cancel()

    switch op.F {
    case "read":
        resp, err := sc.conn.Get(ctx, sc.key)
        if err != nil {
            if isTimeout(err) { return op.AsFail(nil).WithError("timeout") }
            return op.AsInfo(err)
        }
        var elements []int
        if len(resp.Kvs) > 0 {
            json.Unmarshal(resp.Kvs[0].Value, &elements)
        }
        // Convert to a set (map) for the checker.
        s := make(map[int]struct{}, len(elements))
        for _, e := range elements {
            s[e] = struct{}{}
        }
        return op.AsOk(s)
```

### Invoke: Add

Adding an element requires a read-modify-write cycle. etcd's transaction (CAS
on the current value's revision) ensures atomicity — similar to
Verschlimmbesserung's `swap!` in the Clojure tutorial:

```go
    case "add":
        v := op.Value.(int)
        for {
            // Read current value.
            getResp, err := sc.conn.Get(ctx, sc.key)
            if err != nil {
                if isTimeout(err) { return op.AsInfo(nil).WithError("timeout") }
                return op.AsInfo(err)
            }

            var current []int
            var modRev int64
            if len(getResp.Kvs) > 0 {
                json.Unmarshal(getResp.Kvs[0].Value, &current)
                modRev = getResp.Kvs[0].ModRevision
            }

            // Append the new element.
            next, _ := json.Marshal(append(current, v))

            // Commit only if nobody else changed the key since our read.
            txn := sc.conn.Txn(ctx).
                If(clientv3.Compare(clientv3.ModRevision(sc.key), "=", modRev)).
                Then(clientv3.OpPut(sc.key, string(next)))
            txnResp, err := txn.Commit()
            if err != nil {
                if isTimeout(err) { return op.AsInfo(nil).WithError("timeout") }
                return op.AsInfo(err)
            }
            if txnResp.Succeeded {
                return op.AsOk(v)
            }
            // Another writer won the race — retry.
        }
    }
    return op
}
```

The retry loop is exactly what `swap!` does under the hood in the Clojure
version.

## The Workload Function

Package the client, checker, and generators together as a *workload* — a
reusable bundle that can be dropped into any test:

```go
// SetWorkload bundles everything needed for the set test.
type SetWorkload struct {
    Client         client.Client
    Checker        checker.Checker
    Generator      generator.Generator
    FinalGenerator generator.Generator
}

// NewSetWorkload returns a workload for the set test.
func NewSetWorkload(opts cli.Options) SetWorkload {
    return SetWorkload{
        Client:  &SetClient{key: "a-set"},
        Checker: checker.Set(), // built-in: checks ok-adds ⊆ final-read
        Generator: generator.Map(
            func(i int) jepsen.Op {
                return jepsen.Op{Type: "invoke", F: "add", Value: i}
            },
            generator.Range(), // 0, 1, 2, …
        ),
        FinalGenerator: generator.Once(jepsen.Op{Type: "invoke", F: "read"}),
    }
}
```

`checker.Set()` is a built-in Jepsen checker for exactly this pattern: it
verifies that every element with a confirmed `"ok"` add is present in the
final read, and reports any that are lost or unexpected.

`generator.Once(op)` emits a single operation — one final read after all adds
are done.

## Splitting Into a Support Package

The `SetClient` needs `clientURL`, which is also used by the register `Client`.
To avoid duplication, move the URL helpers to a shared `support.go` in the
same package:

```go
// support.go
package main

import "fmt"

func nodeURL(node string, port int) string {
    return fmt.Sprintf("http://%s:%d", node, port)
}
func peerURL(node string) string   { return nodeURL(node, 2380) }
func clientURL(node string) string { return nodeURL(node, 2379) }
```

Remove them from `db.go` and `client.go`.

## Integrating the Workload

Back in `main.go`, build the full test from a workload. We use `gen.Phases`
to sequence the add phase (with nemesis) and the final read (after healing):

```go
import "github.com/jepsen-io/jepsen/checker"

func etcdTest(opts cli.Options) tests.Test {
    quorum    := opts.Bool("quorum")
    rate      := opts.Float64("rate")

    wl := NewSetWorkload(opts)

    return tests.NoopTest().Merge(opts).Merge(tests.Test{
        Name:    fmt.Sprintf("etcd q=%v set", quorum),
        Quorum:  quorum,
        OS:      debian.OS,
        DB:      newDB("v3.1.5"),
        Nemesis: nemesis.PartitionRandomHalves(),
        Client:  wl.Client,
        Checker: checker.Compose(map[string]checker.Checker{
            "perf":    checker.Perf(),
            "workload": wl.Checker,
        }),
        Generator: generator.Phases(
            // Phase 1: adds with nemesis running
            generator.Pipeline(
                wl.Generator,
                generator.Stagger(time.Duration(float64(time.Second)/rate)),
                generator.Nemesis(
                    generator.Cycle(
                        generator.Sleep(5*time.Second),
                        jepsen.Op{Type: "info", F: "start"},
                        generator.Sleep(5*time.Second),
                        jepsen.Op{Type: "info", F: "stop"},
                    ),
                ),
                generator.TimeLimit(opts.TimeLimit),
            ),
            // Phase 2: stop nemesis, wait for recovery
            generator.Log("Healing cluster"),
            generator.Nemesis(generator.Once(jepsen.Op{Type: "info", F: "stop"})),
            generator.Log("Waiting for recovery"),
            generator.Sleep(10*time.Second),
            // Phase 3: single final read (clients only)
            generator.Clients(wl.FinalGenerator),
        ),
    })
}
```

`generator.Phases(...)` sequences generators: the next phase starts only after
the previous one is exhausted. `generator.Clients(gen)` routes ops only to
regular workers, not the nemesis.

```bash
$ go run . test --time-limit 10 --concurrency 10 -r 0.5
...
INFO worker 2  invoke  add   0
INFO worker 2  ok      add   0
INFO worker 2  invoke  add   1
INFO worker 2  ok      add   1
...
INFO nemesis   Healing cluster
INFO nemesis   invoke  stop  <nil>
INFO nemesis   ok      stop  network-healed
INFO nemesis   Waiting for recovery
...
INFO worker 4  invoke  read  <nil>
INFO worker 4  ok      read  map[0:{} 1:{} 2:{} 3:{} ... 55:{}]
...
{valid:true lost:{} recovered:{} ok:[0..55] lost-frac:0 ok-frac:1}

Everything looks good! ヽ('ー`)ノ
```

55 adds, all preserved in the final read. If any were lost, they'd appear in
the `lost` set.

## Multiple Workloads

Let's package the register test as a workload too and let the user pick:

```go
// RegisterWorkload returns the linearizable register workload.
func RegisterWorkload(opts cli.Options) Workload {
    opsPerKey := opts.Int("ops-per-key")
    return Workload{
        Client: &Client{},
        Checker: independent.Checker(
            checker.Compose(map[string]checker.Checker{
                "linear":   checker.Linearizable(checker.LinearizableOpts{
                    Model:     model.CASRegister(),
                    Algorithm: checker.Linear,
                }),
                "timeline": timeline.HTML(),
            }),
        ),
        Generator: independent.ConcurrentGenerator(
            10,
            independent.Range(),
            func(k int) generator.Generator {
                return generator.Pipeline(
                    generator.Mix(r, w, cas),
                    generator.Limit(opsPerKey),
                )
            },
        ),
    }
}

var workloads = map[string]func(cli.Options) Workload{
    "register": RegisterWorkload,
    "set":      NewSetWorkload,
}
```

Add a `--workload` flag:

```go
var cliOpts = []cli.OptSpec{
    {
        Short:   "w",
        Long:    "workload",
        Help:    "Which workload to run.",
        Missing: "must be one of: " + cli.OneOf(workloads),
        Validate: func(v interface{}) error {
            if _, ok := workloads[v.(string)]; !ok {
                return fmt.Errorf("must be one of: %s", cli.OneOf(workloads))
            }
            return nil
        },
    },
    // … -q, -r, --ops-per-key as before
}
```

Update `etcdTest` to look up the workload by name:

```go
func etcdTest(opts cli.Options) tests.Test {
    quorum      := opts.Bool("quorum")
    workloadFn  := workloads[opts.String("workload")]
    wl          := workloadFn(opts)
    ...
}
```

Now a missing or invalid `--workload` produces a clear error:

```bash
$ go run . test --time-limit 10 --concurrency 10 -r 0.5
--workload must be one of: register, set

$ go run . test --time-limit 10 --concurrency 10 -r 0.5 -w set
...
$ go run . test --time-limit 10 --concurrency 10 -r 0.5 -w register
...
```

That's the end of the tutorial! From here you might try:

- Moving the register workload into its own file (`register.go`)
- Extending the set test to use independent keys (multiple sets in parallel)
- Adding more nemesis types (node kills, clock skew, …)

Thanks for reading!
