# Tutorial (Go Edition)

This tutorial walks you through writing a Jepsen test from scratch. This is a
Go translation of the original Clojure tutorial — all Jepsen concepts are
identical, but the code uses Go instead. If you know Go and not Clojure, start
here.

> **Note on the Go API**: The Jepsen library is written in Clojure, but this
> tutorial assumes a hypothetical Go binding (`github.com/jepsen-io/jepsen`)
> with an equivalent API. The package names, interface names, and function
> names mirror the Clojure originals. The goal is to teach Jepsen concepts
> using a language you already know.

1. [Test Scaffolding](01-scaffolding.md)
2. [Database Automation](02-db.md)
3. [Writing a Client](03-client.md)
4. [Checking Correctness](04-checker.md)
5. [Introducing Faults](05-nemesis.md)
6. [Refining Tests](06-refining.md)
7. [Tuning with Parameters](07-parameters.md)
8. [Adding a Set Test](08-set.md)
