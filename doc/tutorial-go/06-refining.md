# Refining Tests

Our test found a fault, but we got there by lucky guessing. Let's make it
faster, clearer, and more powerful.

## The Concurrency Problem

Jepsen's linearizability checker searches through every permutation of
concurrent operations looking for a consistent history. That search is
exponential in the number of *concurrent* operations.

When an operation crashes (returns `"info"` or throws), Jepsen abandons the
worker thread and lets it start a fresh operation. But the crashed operation
might still be in-flight — the server may execute it at any time in the
future. This means a crashed operation is concurrent with **every subsequent
operation** for the rest of the history.

More crashes → more concurrency → exponentially slower checking. Our first
goal is to reduce the number of crashed operations.

## Converting Crashed Reads to Failures

A read is *idempotent*: whether it succeeds or times out, the system state is
unchanged. So a timed-out read is safe to mark as `"fail"` instead of
`"info"` — we know for certain it had no effect.

```go
func (c *Client) Invoke(test *jepsen.Test, op jepsen.Op) jepsen.Op {
    ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
    defer cancel()

    switch op.F {
    case "read":
        resp, err := c.conn.Get(ctx, "foo")
        if err != nil {
            if isTimeout(err) {
                return op.AsFail(nil).WithError("timeout")
            }
            return op.AsInfo(err)
        }
        return op.AsOk(parseValue(resp))

    case "write":
        val := fmt.Sprintf("%d", op.Value.(int))
        _, err := c.conn.Put(ctx, "foo", val)
        if err != nil {
            if isTimeout(err) {
                return op.AsInfo(nil).WithError("timeout")
            }
            return op.AsInfo(err)
        }
        return op.AsOk(op.Value)

    case "cas":
        pair := op.Value.([2]int)
        old, new_ := pair[0], pair[1]
        txn := c.conn.Txn(ctx).
            If(clientv3.Compare(clientv3.Value("foo"), "=", fmt.Sprintf("%d", old))).
            Then(clientv3.OpPut("foo", fmt.Sprintf("%d", new_)))
        resp, err := txn.Commit()
        if err != nil {
            if isTimeout(err) {
                return op.AsInfo(nil).WithError("timeout")
            }
            return op.AsInfo(err)
        }
        if !resp.Succeeded {
            return op.AsFail(op.Value)
        }
        return op.AsOk(op.Value)
    }
    return op
}

func isTimeout(err error) bool {
    return errors.Is(err, context.DeadlineExceeded) ||
        strings.Contains(err.Error(), "deadline exceeded")
}
```

Key distinction:
- **read timeout** → `"fail"` (idempotent: definitely didn't change state)
- **write / cas timeout** → `"info"` (non-idempotent: may or may not have happened)

Now the log shows short timeout annotations instead of long stack traces:

```
INFO worker 4  info  cas  [4 4]  timeout
```

## Independent Keys

We have a working test for a single linearizable key, but crashed operations
will still accumulate over time and eventually make the history too expensive
to check. The solution: *bound* the history on any single key, while still
running enough operations to expose concurrency bugs.

Because operations on independent keys linearize independently, we can run
the same test over *many* keys in parallel. The `jepsen/independent` package
provides the machinery.

### Updating the Generator

Wrap the per-key generator in `independent.ConcurrentGenerator`:

```go
import "github.com/jepsen-io/jepsen/independent"

Generator: generator.Pipeline(
    independent.ConcurrentGenerator(
        10,           // threads per key
        independent.Range(), // infinite sequence of integer keys: 0, 1, 2, …
        func(k int) generator.Generator {
            return generator.Pipeline(
                generator.Mix(r, w, cas),
                generator.Stagger(20*time.Millisecond),
                generator.Limit(100), // at most 100 ops per key
            )
        },
    ),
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
```

`ConcurrentGenerator` assigns 10 worker threads to each key and picks keys
from an infinite integer sequence. The inner generator (per-key) is capped at
100 ops so no single key's history grows unbounded.

`ConcurrentGenerator` changes each operation's `Value` from `v` to `[key, v]`.
For example a write of `3` on key `7` becomes `Value: [7, 3]`.

### Updating the Client

The client must now extract the key from `op.Value`:

```go
func (c *Client) Invoke(test *jepsen.Test, op jepsen.Op) jepsen.Op {
    ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
    defer cancel()

    kv := op.Value.(independent.KV) // {Key: int, Value: interface{}}
    k := fmt.Sprintf("%d", kv.Key)

    switch op.F {
    case "read":
        resp, err := c.conn.Get(ctx, k)
        if err != nil {
            if isTimeout(err) {
                return op.AsFail(nil).WithError("timeout")
            }
            return op.AsInfo(err)
        }
        v := parseValue(resp)
        return op.AsOk(independent.KV{Key: kv.Key, Value: v})

    case "write":
        val := fmt.Sprintf("%d", kv.Value.(int))
        _, err := c.conn.Put(ctx, k, val)
        if err != nil {
            if isTimeout(err) { return op.AsInfo(nil).WithError("timeout") }
            return op.AsInfo(err)
        }
        return op.AsOk(op.Value)

    case "cas":
        pair := kv.Value.([2]int)
        old, new_ := pair[0], pair[1]
        txn := c.conn.Txn(ctx).
            If(clientv3.Compare(clientv3.Value(k), "=", fmt.Sprintf("%d", old))).
            Then(clientv3.OpPut(k, fmt.Sprintf("%d", new_)))
        resp, err := txn.Commit()
        if err != nil {
            if isTimeout(err) { return op.AsInfo(nil).WithError("timeout") }
            return op.AsInfo(err)
        }
        if !resp.Succeeded {
            return op.AsFail(op.Value)
        }
        return op.AsOk(op.Value)
    }
    return op
}
```

Note that for a read we wrap the value in `independent.KV` — this special type
lets `jepsen/independent` split the history into per-key sub-histories for
separate analysis.

### Updating the Checker

Wrap the single-key checker in `independent.Checker` to get a family of
per-key checkers for free:

```go
Checker: checker.Compose(map[string]checker.Checker{
    "perf": checker.Perf(),
    "indep": independent.Checker(
        checker.Compose(map[string]checker.Checker{
            "linear":   checker.Linearizable(checker.LinearizableOpts{
                Model:     model.CASRegister(),
                Algorithm: checker.Linear,
            }),
            "timeline": timeline.HTML(),
        }),
    ),
}),
```

### Concurrency Must Be a Multiple of Threads-Per-Key

The default concurrency is 5 threads. With 10 threads per key, we need at
least 10:

```bash
$ go run . test --time-limit 30 --concurrency 100
```

With 100 threads, Jepsen runs 10 keys concurrently, each with 10 threads.
The log will now show key numbers alongside values:

```
142  invoke  read   [134 nil]
67   invoke  read   [133 nil]
66   ok      read   [133 1]
181  ok      write  [135 3]
111  fail    cas    [131 [0 0]]
```

Each key's history is short enough to check quickly, but we're running far
more total operations. This is the sweet spot.

We've hardcoded a lot of values. Let's make some [configurable](07-parameters.md)
at the command line.
