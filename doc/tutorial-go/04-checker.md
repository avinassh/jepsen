# Checking Correctness

With the generator and clients performing operations, we have a history to
analyze. Jepsen uses a *model* to represent the abstract behavior of a system,
and a *checker* to verify whether the history conforms to that model.

## The Model Interface

Knossos (Jepsen's checker library) defines a `Model` interface:

```go
// from github.com/jepsen-io/knossos/model
type Model interface {
    // Step applies op to the model and returns the new model state.
    // If the operation is inconsistent with the model, return an
    // Inconsistent value instead.
    Step(op jepsen.Op) Model
}
```

`Step` is a pure function: it takes the current model state and an operation,
and returns either a new valid model state or an `Inconsistent` sentinel that
carries a human-readable explanation of what went wrong.

Knossos ships a `CASRegister` model that matches exactly what we're building.
Here's what it looks like under the hood:

```go
// CASRegister is a single integer register supporting read/write/cas.
type CASRegister struct {
    Value interface{} // nil or int
}

func (r CASRegister) Step(op jepsen.Op) Model {
    switch op.F {
    case "write":
        return CASRegister{Value: op.Value}
    case "cas":
        pair := op.Value.([2]int)
        cur, next := pair[0], pair[1]
        if r.Value == cur {
            return CASRegister{Value: next}
        }
        return Inconsistent(fmt.Sprintf(
            "can't CAS %v from %v to %v", r.Value, cur, next))
    case "read":
        if op.Value == nil || op.Value == r.Value {
            return r // reads of nil always pass (op may not have returned)
        }
        return Inconsistent(fmt.Sprintf(
            "can't read %v from register %v", op.Value, r.Value))
    }
    return r
}
```

You don't need to write this yourself — Knossos provides it. The point is to
understand what the model does: it tracks the register's current value and
rejects any history where the values don't line up.

## Adding a Checker

We specify a `:checker` in the test that uses the Knossos linearizability
checker with the `CASRegister` model:

```go
import (
    "github.com/jepsen-io/jepsen/checker"
    "github.com/jepsen-io/knossos/model"
)

func etcdTest(opts cli.Options) tests.Test {
    return tests.NoopTest().Merge(opts).Merge(tests.Test{
        Name:    "etcd",
        OS:      debian.OS,
        DB:      newDB("v3.1.5"),
        Client:  &Client{},
        Checker: checker.Linearizable(checker.LinearizableOpts{
            Model:     model.CASRegister(),
            Algorithm: checker.Linear,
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

`checker.Linearizable` verifies that every operation appears to take place
atomically at some point between its invocation and completion — the definition
of linearizability.

```bash
$ go run . test
...
INFO jepsen.core {valid:true
  configs:[{model:{value:3} last-op:{process:1 type:ok f:write value:3}}]
  analyzer:linear}

Everything looks good! ヽ('ー`)ノ
```

The last write in this history was `3`, and the checker's final model value is
also `3`. The history is linearizable.

## Multiple Checkers

Checkers can produce many kinds of output: data structures, images, interactive
HTML. Use `checker.Compose` to run several at once:

```go
Checker: checker.Compose(map[string]checker.Checker{
    "perf":   checker.Perf(),
    "linear": checker.Linearizable(checker.LinearizableOpts{
        Model:     model.CASRegister(),
        Algorithm: checker.Linear,
    }),
}),
```

If you have `gnuplot` installed, `checker.Perf()` generates latency and
throughput graphs at `store/latest/latency-raw.png`:

```bash
$ go run . test
...
$ open store/latest/latency-raw.png
```

## HTML Timeline

Jepsen can also generate an interactive HTML visualization showing which
operations were concurrent, which succeeded, which failed, and so on:

```go
import "github.com/jepsen-io/jepsen/checker/timeline"

Checker: checker.Compose(map[string]checker.Checker{
    "perf":     checker.Perf(),
    "linear":   checker.Linearizable(checker.LinearizableOpts{
        Model:     model.CASRegister(),
        Algorithm: checker.Linear,
    }),
    "timeline": timeline.HTML(),
}),
```

```bash
$ go run . test
...
$ open store/latest/timeline.html
```

With a passing test in hand, let's [introduce failures](05-nemesis.md) into
the system.
