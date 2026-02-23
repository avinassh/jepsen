# Writing a Client

A Jepsen *client* takes *invocation operations* and applies them to the system
being tested, returning *completion operations*. For our etcd test we model the
system as a single register — one key holding an integer — and support three
operations: `read`, `write`, and `cas` (compare-and-set).

## Operations

In Go, a Jepsen operation is a struct:

```go
// from github.com/jepsen-io/jepsen
type Op struct {
    Type  string      // "invoke", "ok", "fail", "info"
    F     string      // what function to apply: "read", "write", "cas", …
    Value interface{} // the operation's value; anything you like
}
```

We write small generator functions that produce invocation operations — these
are the "inputs" our workers will fire at the database:

```go
// r, w, cas are generator functions: they accept (test, process) and return
// an invoke op.  The (_, _) signature is required by the generator interface.
func r(_ *jepsen.Test, _ int) jepsen.Op {
    return jepsen.Op{Type: "invoke", F: "read", Value: nil}
}

func w(_ *jepsen.Test, _ int) jepsen.Op {
    return jepsen.Op{Type: "invoke", F: "write", Value: rand.Intn(5)}
}

func cas(_ *jepsen.Test, _ int) jepsen.Op {
    return jepsen.Op{Type: "invoke", F: "cas", Value: [2]int{rand.Intn(5), rand.Intn(5)}}
}
```

`:invoke` means "we are about to try this". When the operation completes the
client returns a copy with `Type` set to `"ok"` (success), `"fail"` (known
failure, no state change), or `"info"` (unknown — may or may not have taken
effect).

## The Client Interface

```go
// from github.com/jepsen-io/jepsen/client
type Client interface {
    // Open returns a copy of the client connected to node.
    Open(test *jepsen.Test, node string) (Client, error)
    // Setup initialises any data structures the test needs.
    Setup(test *jepsen.Test) error
    // Invoke applies op to the system and returns the completion op.
    Invoke(test *jepsen.Test, op jepsen.Op) jepsen.Op
    // Teardown cleans up anything Setup created.
    Teardown(test *jepsen.Test) error
    // Close releases network connections.
    Close(test *jepsen.Test) error
}
```

We start with a stub that compiles but does nothing, in `client.go`:

```go
package main

import (
    "github.com/jepsen-io/jepsen"
    "github.com/jepsen-io/jepsen/client"
    clientv3 "go.etcd.io/etcd/client/v3"
)

// Client holds the etcd connection for one worker.
type Client struct {
    conn *clientv3.Client
}

func (c *Client) Open(test *jepsen.Test, node string) (client.Client, error) {
    return c, nil
}

func (c *Client) Setup(test *jepsen.Test) error  { return nil }
func (c *Client) Invoke(test *jepsen.Test, op jepsen.Op) jepsen.Op { return op }
func (c *Client) Teardown(test *jepsen.Test) error { return nil }
func (c *Client) Close(test *jepsen.Test) error   { return nil }
```

The lifecycle works like this:

1. The test starts with a single *seed* `Client{conn: nil}`.
2. Jepsen calls `Open` to get a *connected* client for each node.
3. `Setup` runs once per connected client to create tables / fixtures.
4. `Invoke` is called repeatedly for the duration of the test.
5. `Teardown` cleans up, then `Close` releases the connection.

Register the seed client in `main.go`:

```go
func etcdTest(opts cli.Options) tests.Test {
    return tests.NoopTest().Merge(opts).Merge(tests.Test{
        Name:   "etcd",
        OS:     debian.OS,
        DB:     newDB("v3.1.5"),
        Client: &Client{},
    })
}
```

## Connecting to etcd

Fill in `Open` to establish a real connection:

```go
func (c *Client) Open(test *jepsen.Test, node string) (client.Client, error) {
    conn, err := clientv3.New(clientv3.Config{
        Endpoints:   []string{clientURL(node)},
        DialTimeout: 5 * time.Second,
    })
    if err != nil {
        return nil, err
    }
    return &Client{conn: conn}, nil
}

func (c *Client) Close(_ *jepsen.Test) error {
    return c.conn.Close()
}
```

The seed client (`conn == nil`) never dials; `Open` produces the connected
clients Jepsen will actually use.

## Reads

Let's start with fifteen seconds of reads, staggered about a second apart.
Update `etcdTest` to set a generator:

```go
import "github.com/jepsen-io/jepsen/generator"

func etcdTest(opts cli.Options) tests.Test {
    return tests.NoopTest().Merge(opts).Merge(tests.Test{
        Name:      "etcd",
        OS:        debian.OS,
        DB:        newDB("v3.1.5"),
        Client:    &Client{},
        Generator: generator.Pipeline(
            generator.Stagger(time.Second, r),
            generator.Nemesis(nil),
            generator.TimeLimit(15*time.Second),
        ),
    })
}
```

- `generator.Stagger(d, gen)` — add random delays averaging `d` between ops.
- `generator.Nemesis(nil)` — pass `nil` ops to the nemesis (nothing to do yet).
- `generator.TimeLimit(d)` — stop after `d` of actual operation time.

Running now throws errors because `Invoke` still returns `op` unchanged with
`Type: "invoke"`. Jepsen expects a *completion* type (`"ok"`, `"fail"`, or
`"info"`):

```
WARN jepsen.worker Process 0 crashed
invalid completion: type should be ok/fail/info, f and process must match
```

Let's handle reads in `Invoke`:

```go
func (c *Client) Invoke(test *jepsen.Test, op jepsen.Op) jepsen.Op {
    ctx := context.Background()
    switch op.F {
    case "read":
        resp, err := c.conn.Get(ctx, "foo")
        if err != nil {
            return op.AsInfo(err)
        }
        var value interface{}
        if len(resp.Kvs) > 0 {
            n, _ := strconv.Atoi(string(resp.Kvs[0].Value))
            value = n
        }
        return op.AsOk(value)
    }
    return op
}
```

`op.AsOk(v)` returns a copy of `op` with `Type="ok"` and `Value=v`.
`op.AsInfo(err)` marks the result as indeterminate (we don't know if it
happened or not).

```bash
$ go run . test
INFO jepsen.util worker 2  invoke read <nil>
INFO jepsen.util worker 2  ok     read <nil>
INFO jepsen.util worker 0  invoke read <nil>
INFO jepsen.util worker 0  ok     read <nil>
```

The key doesn't exist yet so we read `nil`. We need writes.

## Writes

Update the generator to mix reads and writes:

```go
Generator: generator.Pipeline(
    generator.Mix(r, w),
    generator.Stagger(time.Second),
    generator.Nemesis(nil),
    generator.TimeLimit(15*time.Second),
),
```

Handle writes in `Invoke`:

```go
    case "write":
        val := fmt.Sprintf("%d", op.Value.(int))
        _, err := c.conn.Put(ctx, "foo", val)
        if err != nil {
            return op.AsInfo(err)
        }
        return op.AsOk(op.Value)
```

etcd stores strings; we convert integers to strings on write and parse them
back on read. That's the equivalent of the Clojure `parse-long-nil` helper —
Go's `strconv.Atoi` already handles this, and we can pass through `nil` by
checking `len(resp.Kvs) == 0`:

```bash
$ go run . test
...
INFO worker 4  invoke write 0
INFO worker 4  ok     write 0
INFO worker 0  invoke read  <nil>
INFO worker 0  ok     read  0
```

## Compare and Set

Add `cas` to the mix:

```go
Generator: generator.Pipeline(
    generator.Mix(r, w, cas),
    ...
),
```

The official etcd v3 API doesn't have a CAS call but we can build one with a
transaction:

```go
    case "cas":
        pair := op.Value.([2]int)
        old, new_ := pair[0], pair[1]
        oldStr := fmt.Sprintf("%d", old)
        newStr := fmt.Sprintf("%d", new_)

        txn := c.conn.Txn(ctx).
            If(clientv3.Compare(clientv3.Value("foo"), "=", oldStr)).
            Then(clientv3.OpPut("foo", newStr))
        resp, err := txn.Commit()
        if err != nil {
            return op.AsInfo(err)
        }
        if resp.Succeeded {
            return op.AsOk(op.Value)
        }
        return op.AsFail(op.Value)
```

The transaction succeeds only if the current value equals `old`. If it does,
we write `new_` and mark the op `"ok"`. If not, `"fail"`. Thrown errors become
`"info"` (indeterminate).

## Handling the "Key Not Found" Case

If we try a CAS before any write, etcd's `Value` comparison will never match
because the key doesn't exist yet. The transaction will still return
`Succeeded: false`, so we already handle that correctly — it becomes a `"fail"`.

But if we want to surface the specific reason in the history for easier
debugging, we can check for it explicitly:

```go
        if !resp.Succeeded {
            // Distinguish "wrong value" from "key doesn't exist" for clarity.
            gresp, _ := c.conn.Get(ctx, "foo")
            if len(gresp.Kvs) == 0 {
                return op.AsFail(op.Value).WithError("not-found")
            }
            return op.AsFail(op.Value)
        }
```

`op.WithError("not-found")` adds an `:error` annotation that appears at the
end of the log line — it doesn't affect correctness checking, it just makes
the log easier to read:

```bash
INFO worker 0  invoke cas   [1 4]
INFO worker 0  fail   cas   [1 4]  not-found
```

With the client complete, it's time to analyze results using a
[checker](04-checker.md).
