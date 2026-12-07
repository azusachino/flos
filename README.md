# flos

Flos is a topic-focused, executable learning project for distributed systems concepts. Each concept combines explanatory documentation, compilable source code, deterministic tests, and a containerized experiment.

Apache Flink is the first technology; Netty is the second.

The Flink runtime baseline matches the production compatibility line: Apache Flink 2.2.1, Java 17, and Flink Kubernetes Operator 1.15.0. Podman Compose provides the local learning runtime; the Kubernetes operator remains a distinct deployment target. The Netty labs (event loop, framing, backpressure, connection lifecycle) run as standalone servers with no external services.

## Quick start

```sh
mise install
make setup
make check
make docs
```

Run the Flink lab with Podman:

```sh
make flink-package
make flink-up
make flink-smoke
make flink-down
```

The Flink dashboard is available at <http://localhost:8081> while the environment is running.

Run a Netty lab, no containers required:

```sh
make netty-event-loop
```

## Quick check

`make check` runs the formatting check, lint, and the Maven test suite. It is the expected gate before opening a pull request.

```sh
make check
```

For docs or packaging changes, `make validate` is the fuller run. Use `make docs` to preview the tutorial locally, and `make docs-check` to run the strict docs build and frontmatter check.

`make clean` removes Maven build outputs and generated `site/` files.

## Repository map

- `modules/` contains the Maven technology modules and executable labs.
- `docs/` contains the MkDocs Material tutorial.
- `environments/` contains Podman Compose-compatible environments.
- `vendor/` contains shallow, ignored-worktree submodules pinned to the matching upstream releases.
- `scripts/` contains uv-managed Python automation.
- `Makefile` is the public interface for project commands; uv builds the tutorial site and runs Python automation.

See [the setup guide](docs/setup.md), [the architecture](docs/architecture.md), and [the content conventions](docs/contributing/content-conventions.md).

Initialize the optional upstream source references with:

```sh
git submodule update --init --depth 1
```
