# Tuning with Parameters

We currently toggle quorum reads by editing source code. It'd be nicer to flip
them from the command line, so we can compare behaviour in a single session
without recompiling.

## Adding Custom CLI Flags

Jepsen's CLI lets you add extra flags via `cli.OptSpec`. Each entry describes
one flag: short name, long name, description, default value, and a parse
function.

```go
// ExtraOpts holds our test-specific CLI flags.
type ExtraOpts struct {
    Quorum    bool
    Rate      float64 // requests per second, per thread
    OpsPerKey int
}

var cliOpts = []cli.OptSpec{
    {
        Short:   "q",
        Long:    "quorum",
        Help:    "Use quorum reads instead of reading from any replica.",
        Default: false,
    },
    {
        Short:   "r",
        Long:    "rate",
        Help:    "Approximate requests per second per thread.",
        Default: 10.0,
        Parse:   cli.ParseFloat64,
        Validate: func(v interface{}) error {
            if v.(float64) <= 0 {
                return fmt.Errorf("rate must be positive")
            }
            return nil
        },
    },
    {
        Long:    "ops-per-key",
        Help:    "Maximum operations on any single key.",
        Default: 100,
        Parse:   cli.ParseInt,
        Validate: func(v interface{}) error {
            if v.(int) <= 0 {
                return fmt.Errorf("must be a positive integer")
            }
            return nil
        },
    },
}
```

Pass the opt specs to `cli.SingleTestCmd`:

```go
func main() {
    cli.Run(
        cli.SingleTestCmd(etcdTest, cli.WithOptSpecs(cliOpts...)),
        cli.ServeCmd(),
    )
}
```

Now the parsed flag values land in `opts.Extra` (a `map[string]interface{}`),
or you can bind them directly to a struct:

```go
func etcdTest(opts cli.Options) tests.Test {
    quorum    := opts.Bool("quorum")
    rate      := opts.Float64("rate")
    opsPerKey := opts.Int("ops-per-key")
    ...
}
```

Run with `-q` to see the new option reflected:

```bash
$ go run . test -q --time-limit 30 --concurrency 100
jepsen.cli - Test options: {concurrency:100 quorum:true rate:10 ops-per-key:100 ...}
```

Without `-q` the flag defaults to `false`.

## Using the Flags in the Client

Pass `quorum` through the test so `Invoke` can use it:

```go
func etcdTest(opts cli.Options) tests.Test {
    quorum    := opts.Bool("quorum")
    rate      := opts.Float64("rate")
    opsPerKey := opts.Int("ops-per-key")

    return tests.NoopTest().Merge(opts).Merge(tests.Test{
        // Bake the boolean into the name for easy log scanning.
        Name:    fmt.Sprintf("etcd q=%v", quorum),
        // Store it so Invoke can read it.
        Quorum:  quorum,
        OS:      debian.OS,
        DB:      newDB("v3.1.5"),
        Client:  &Client{},
        Nemesis: nemesis.PartitionRandomHalves(),
        ...
    })
}
```

In `Invoke`, replace the hardcoded `Get` with one that respects the flag:

```go
    case "read":
        var getOpts []clientv3.OpOption
        if !test.Quorum {
            // Allow reading from any replica (may be stale).
            getOpts = append(getOpts, clientv3.WithSerializable())
        }
        resp, err := c.conn.Get(ctx, k, getOpts...)
```

With quorum reads (`-q`), the leader processes every read through Raft — fully
linearizable. Without it, any replica can serve the read — fast, but stale.

## Plugging Rate and Ops-Per-Key into the Generator

Replace the hardcoded `20ms` and `100` with the CLI values:

```go
        Generator: generator.Pipeline(
            independent.ConcurrentGenerator(
                10,
                independent.Range(),
                func(key int) generator.Generator {
                    return generator.Pipeline(
                        generator.Mix(r, w, cas),
                        generator.Stagger(time.Duration(float64(time.Second)/rate)),
                        generator.Limit(opsPerKey),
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

Now you can control all three dimensions from the command line:

```bash
# Fast, aggressive — finds bugs, but checking may be slow:
$ go run . test --time-limit 60 --concurrency 100 -q

# Slow, easy to check — less likely to find bugs:
$ go run . test --time-limit 10 --concurrency 10 --ops-per-key 10 -r 1
```

## Seeing the Bug Again

With the flag in place, toggle quorum off and you'll see stale reads return:

```bash
$ go run . test --time-limit 60 --concurrency 100 -q
...
Everything looks good! ヽ('ー`)ノ

$ go run . test --time-limit 60 --concurrency 100
...
Analysis invalid! (ﾉಥ益ಥ）ﾉ ┻━┻
```

## A Note on Checker Complexity

Linearizability checking is NP-hard. A few extra concurrent (crashed) operations
can push runtime from seconds to days. The `--ops-per-key` and `-r` knobs let
you dial down aggression when the checker gets stuck. But there's no escaping
the fundamental tradeoff: less aggressive tests check faster but miss more
bugs.

One way out: verify a *weaker* property that's checkable in polynomial time.
Let's [add a set test](08-set.md) that does exactly that.
