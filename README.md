# Embers

Embers provides the F1R3Sky API for wallets, agents and agent teams.
It submits contracts to F1R3FLY validators and reads state from observers.

Use the [deployment guide](docs/deployment.md) to run the service.
Start with the Rust checks below to work without a live node.

## Workspace

The [Cargo workspace](Cargo.toml) contains five Rust 2024 packages.

| Package | Responsibility |
| --- | --- |
| [embers](packages/embers/) | Poem HTTP API, domain services, [Rholang templates](packages/embers/templates/) and OpenAPI schema generation |
| [firefly-client](packages/firefly-client/) | Node reads, writes, events and contract rendering |
| [firefly-client-macros](packages/firefly-client-macros/src/lib.rs) | Derive macros for `IntoValue` and `Render` |
| [events-sync](packages/events-sync/src/main.rs) | Publish and receive AT Protocol event updates |
| [state-sync](packages/state-sync/src/main.rs) | Upload and download PostgreSQL snapshots |

## Rust checks

Install stable Rust, nightly Rust with rustfmt and Clippy, `cargo-make`, `cargo-audit` and the Protocol Buffers compiler (`protoc`).
The [client build script](packages/firefly-client/build.rs) compiles the local protocol definitions.
Run these commands from the repository root.

```sh
cargo build --workspace --locked
cargo make format-check
cargo make audit
cargo make check --all-targets
cargo make clippy
cargo make test
```

The [root tasks](Makefile.toml) select nightly for formatting and Clippy.
Use `cargo make format` to apply formatting.
For a focused test, run `cargo test -p firefly-client --test rendering`.

Run `cargo make embers generate-schema` to write `packages/embers/schema.json` with the [schema generator](packages/embers/src/generate_schema.rs).
Keep this generated file out of commits.

## Python tests

The [Python project](packages/embers/pyproject.toml) uses Poetry and Python 3.13 in continuous integration (CI).
Run the following commands from the repository root.

```sh
cd packages/embers
poetry install
poetry run ruff format --check
poetry run ruff check
```

**Test collection prerequisite**
The [test client](packages/embers/tests/client.py) imports `Crypto.Hash.keccak`.
The current [Poetry lockfile](packages/embers/poetry.lock) does not supply it.
In a disposable Poetry environment, install PyCryptodome for local collection.
Run these commands from `packages/embers`.

```sh
poetry run python -m pip install --only-binary=:all: pycryptodome
poetry run pytest --collect-only
```

The [CI workflow](.github/workflows/embers.yaml) runs the two Ruff checks.
It excludes changes confined to documentation and Docker paths through path filters.
The Python tests require a running service and can change node state.

1. Start the [local clusters and API](docs/deployment.md#local-node-clusters) in separate terminals.
2. From `packages/embers`, run `poetry run pytest tests/api/agents/test_create.py` for a focused test.
3. Run `poetry run pytest` for the configured suite. Check skips and external service requirements.

## Documentation

- [Agent instructions and documentation checks](AGENTS.md)
- [Roadmap](docs/roadmap.md), [active work](docs/ToDos.md), [backlog](docs/Backlog.md) and [history](docs/CompletedTasks.md)
- [User stories](docs/UserStories.md) and [user flows](docs/User-Flows.md)
- [Bluesky architecture notes](docs/bsky-architecture.md) and [migration options](docs/pds-to-firefly-migration.md)
