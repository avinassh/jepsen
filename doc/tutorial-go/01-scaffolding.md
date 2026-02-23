# Test Scaffolding

In this tutorial we're going to write a test for etcd: a distributed consensus
system. Type the code yourself even if you don't understand everything yet —
it'll help you learn faster.

We begin by creating a new Go module in any directory.

```bash
$ mkdir jepsen-etcdemo && cd jepsen-etcdemo
$ go mod init github.com/yourname/jepsen-etcdemo
go: creating new go.mod: module github.com/yourname/jepsen-etcdemo
$ ls
go.mod
```

`go.mod` describes the module's name and its dependencies, similar to
`project.clj` in the Clojure world. Let's add Jepsen and an etcd client to it
right away:

```
module github.com/yourname/jepsen-etcdemo

go 1.21

require (
    github.com/jepsen-io/jepsen v0.2.1
    go.etcd.io/etcd/client/v3 v3.5.0
)
```

Run `go mod tidy` to download dependencies:

```bash
$ go mod tidy
```

## Hello, World

Create `main.go`. This is where our `main` function lives — the entry point
Jepsen will call to run the test or start the web UI.

```go
package main

import "fmt"

func main() {
    fmt.Println("Hello, world!")
}
```

```bash
$ go run .
Hello, world!
```

## Wiring Up Jepsen's CLI

Jepsen provides scaffolding for argument handling, running tests, logging, etc.
Let's replace our stub with a real Jepsen entry point.

```go
package main

import (
    "github.com/jepsen-io/jepsen/cli"
    "github.com/jepsen-io/jepsen/tests"
)

// etcdTest builds a Jepsen test map from CLI options (nodes, SSH config,
// concurrency, time-limit, …).
func etcdTest(opts cli.Options) tests.Test {
    return tests.NoopTest().Merge(opts)
}

func main() {
    cli.Run(
        cli.SingleTestCmd(etcdTest),
    )
}
```

`cli.SingleTestCmd` wraps a test-building function and wires up standard
Jepsen flags. `tests.NoopTest()` returns an empty test that does nothing — a
safe starting point we'll extend step by step. `Merge` overlays the CLI options
(nodes, SSH credentials, etc.) on top of the base test.

```bash
$ go run .
Usage: go run . COMMAND [OPTIONS ...]
Commands: test
```

With no arguments, Jepsen prints a help message. Let's try the `test` command:

```bash
$ go run . test
13:04:30 INFO  jepsen.cli - Test options:
 {concurrency:5 test-count:1 time-limit:60
  nodes:[n1 n2 n3 n4 n5]
  ssh:{username:root password:root strict-host-key-checking:false}}

INFO jepsen.core - Running test: {name:noop ...}
INFO jepsen.core - Starting nemesis
INFO jepsen.core - Starting worker 0
INFO jepsen.core - Starting worker 1
...
INFO jepsen.core - Run complete, writing
INFO jepsen.core - Analyzing
INFO jepsen.core - Analysis complete
INFO jepsen.core - {valid: true}

Everything looks good! ヽ('ー`)ノ
```

Jepsen starts a nemesis and five workers, gives them nothing to do, writes the
result to `store/`, and prints a brief analysis.

## Overriding the Default Nodes

`NoopTest` defaults to nodes `n1`–`n5`. If yours have different names:

```bash
$ go run . test --node foo.mycluster --node 1.2.3.4
# or pass a file with one hostname per line:
$ go run . test --nodes-file ~/nodes
```

If you hit SSH errors, make sure your SSH agent is running and has keys for all
nodes loaded. See `go run . test --help` for the full flag list:

```bash
$ go run . test --help
  -h, --help
  -n, --node HOSTNAME         Node(s) to run test on (default: n1..n5)
      --nodes-file FILENAME   File with node hostnames, one per line
      --username USER         Login username (default: root)
      --password PASS         sudo password (default: root)
      --concurrency NUMBER    Workers to run (default: 1n = 1×nodes)
      --test-count NUMBER     How many times to repeat the test (default: 1)
      --time-limit SECONDS    Test duration, excluding setup/teardown (default: 60)
```

## The Results Store

Each run creates a new directory under `store/`. The latest run is always
symlinked at `store/latest`:

```bash
$ ls store/latest/
history.txt   jepsen.log   results.edn   test.fressian
```

- `history.txt` — the sequence of operations performed (empty for a noop test)
- `jepsen.log` — a copy of the console log
- `results.edn` — the analysis written at the end of the run
- `test.fressian` — raw machine-readable history for post-hoc analysis

## Adding the Web UI

Jepsen ships a built-in web server for browsing results. Add it alongside the
test command:

```go
func main() {
    cli.Run(
        cli.SingleTestCmd(etcdTest),
        cli.ServeCmd(),
    )
}
```

`cli.Run` accepts multiple command specifications and merges them together,
exactly like the Clojure version does with `merge`.

```bash
$ go run . serve
13:29:21 INFO  jepsen.web - Web server running.
13:29:21 INFO  jepsen.cli - Listening on http://0.0.0.0:8080/
```

Open `http://localhost:8080` in a browser. Leave this terminal window open —
you can browse results without restarting the server between test runs.

With the scaffolding in place, let's write the code to
[set up and tear down the database](02-db.md).
