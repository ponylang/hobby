# hobby

An HTTP server framework for Pony, built on [Stallion](https://github.com/ponylang/stallion).

Design discussions: [overview](https://github.com/ponylang/hobby/discussions/2), [static file serving](https://github.com/ponylang/hobby/discussions/18), [actor-per-request](https://github.com/ponylang/hobby/discussions/41), [shared path tree](https://github.com/ponylang/hobby/discussions/58), [separate build/serve](https://github.com/ponylang/hobby/discussions/79).

<!-- contributor-only -->
## Contributing with an AI assistant

Load the `pony-skills` skill when you start work on this project (see [ponylang/llm-skills](https://github.com/ponylang/llm-skills) to install or update it). Use the Pony skills it identifies for your task.

Read [CONTRIBUTING.md](CONTRIBUTING.md).
<!-- /contributor-only -->

## Linting

Run `make lint` before considering any work done. Fix all issues it reports. `make lint` runs pony-lint, which checks for style and correctness problems in Pony source files. A clean lint run is part of "done" — don't open a PR or report completion with lint issues outstanding.

## Building and testing

```bash
make ssl=3.0.x                      # run unit + integration tests, build examples
make test ssl=3.0.x                 # same (test is the default target)
make test-one t=TestName ssl=3.0.x  # run a single test by name
make unit-tests ssl=3.0.x           # unit tests only
make integration-tests ssl=3.0.x    # integration tests only
make examples ssl=3.0.x             # examples only
make config=debug ssl=3.0.x         # debug build
make clean                          # clean build artifacts + corral cache
make lint                           # run pony-lint
```

`ssl=` is required (hobby uses `crypto` for cookie signing, and the stdlib `net` package links against OpenSSL/LibreSSL): `3.0.x`, `1.1.x`, or `libressl` (CI uses libressl).

## Architecture

Routing and serving are separate phases. `Application` (a `ref` builder) registers routes and interceptors; `Application.build()` validates them and freezes a `BuiltApplication val` — a token that proves the routes compiled, shareable across actors and reusable by several `Server`s. A `Server` (HTTP) or `Server.ssl()` (HTTPS, which requires an `SSLContext val`) takes that token and listens.

Each request runs in its own handler: the route's `HandlerFactory` may spawn an actor that does async work — a database query, an outbound call — and responds when it is ready, so the connection never blocks. Requests are matched by `_Router`, a single immutable segment trie shared across all HTTP methods, with lookup priority static > param > wildcard.

The design rationale for each of these is in the discussions linked at the top.

## Conventions

- `_Unreachable()` goes in the `else` of a `try` whose error path is impossible due to prior checks.
- Integration tests declare `label(): String => "integration"` for selective runs.
- On Linux, integration tests connect to `127.0.0.2` rather than the usual loopback, to dodge the WSL2 Hyper-V mirrored-networking hang (see ponylang/lori#153).
