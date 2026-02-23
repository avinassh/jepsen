# Introducing Faults

The nemesis is a special client, not bound to any particular node, that injects
failures into the cluster. The `jepsen/nemesis` package ships several built-in
failure modes.

## Adding a Network Partition Nemesis

We'll start with the simplest one: randomly split the nodes into two halves
when it receives a `:start` op, and heal the network when it receives a
`:stop`.

```go
import "github.com/jepsen-io/jepsen/nemesis"

func etcdTest(opts cli.Options) tests.Test {
    return tests.NoopTest().Merge(opts).Merge(tests.Test{
        Name:    "etcd",
        OS:      debian.OS,
        DB:      newDB("v3.1.5"),
        Client:  &Client{},
        Nemesis: nemesis.PartitionRandomHalves(),
        Checker: checker.Compose(map[string]checker.Checker{
            "perf":     checker.Perf(),
            "linear":   checker.Linearizable(checker.LinearizableOpts{
                Model:     model.CASRegister(),
                Algorithm: checker.Linear,
            }),
            "timeline": timeline.HTML(),
        }),
        Generator: generator.Pipeline(
            generator.Mix(r, w, cas),
            generator.Stagger(time.Second),
            generator.Nemesis(nil),
            generator.TimeLimit(15*time.Second),
        ),
    })
}
```

Like regular clients, the nemesis draws ops from the generator. Right now the
nemesis generator is `nil`, meaning it has nothing to do. Let's replace that
with a cycling sequence of start/stop operations and increase the time limit:

```go
Generator: generator.Pipeline(
    generator.Mix(r, w, cas),
    generator.Stagger(time.Second),
    generator.Nemesis(
        generator.Cycle(
            generator.Sleep(5*time.Second),
            jepsen.Op{Type: "info", F: "start"},
            generator.Sleep(5*time.Second),
            jepsen.Op{Type: "info", F: "stop"},
        ),
    ),
    generator.TimeLimit(30*time.Second),
),
```

`generator.Cycle(...)` loops the given sequence of generator elements
indefinitely, stopping only when `TimeLimit` cuts it off. This gives us:
5 seconds of normal operation → partition → 5 seconds → heal → repeat.

When the partition fires, some operations will time out:

```
WARN jepsen.worker Process 1 crashed
context deadline exceeded (Client.Timeout exceeded while awaiting headers)
```

Exceptions thrown by `Invoke` are automatically treated as `"info"` ops —
Jepsen records that the operation may or may not have taken effect.

## Finding a Bug

Let's wire up the `--time-limit` flag from the CLI instead of hardcoding it:

```go
Generator: generator.Pipeline(
    generator.Mix(r, w, cas),
    generator.Stagger(time.Second),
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

Now we can control duration from the command line:

```bash
$ go run . test --time-limit 60
```

Let's also speed up the request rate to make interesting behaviors more likely.
Try a tenth of a second between requests:

```go
generator.Stagger(20 * time.Millisecond),
```

Run the test several times:

```bash
$ go run . test --test-count 10
...
model: {msg: can't read 3 from register 4}
...
Analysis invalid! (ﾉಥ益ಥ）ﾉ ┻━┻
```

Knossos found a violation: it believed the register held `4`, but a process
successfully read `3`. Jepsen writes an SVG diagram of the problem:

```bash
$ open store/latest/linear.svg
$ open store/latest/history.txt
```

This is a *stale read*: we saw a value from the past despite more recent writes
having completed. It happens because etcd allows reading the local state of any
replica without going through consensus.

## Fixing the Bug with Quorum Reads

The [etcd v2 API docs](https://coreos.com/etcd/docs/latest/v2/api.html) say:

> If you want a fully linearized read you can pass `quorum=true`.

In the etcd v3 Go client, the equivalent is `clientv3.WithSerializable()` to
opt *out* of linearized reads, or just using the default (which *is* serialized
through the leader). For etcd v3, the fix is to use the default `Get` without
`WithSerializable`:

```go
    case "read":
        resp, err := c.conn.Get(ctx, "foo") // default: linearizable
        ...
```

Or, if you had previously added `clientv3.WithSerializable()` to allow stale
reads, simply remove it.

With quorum/linearizable reads enabled:

```bash
$ go run . test
...
Everything looks good! ヽ('ー`)ノ
```

Congratulations — you've just reproduced (and fixed!) the same stale-read bug
identified in etcd back in 2014.

Take a break! Then let's [refine the test](06-refining.md).
