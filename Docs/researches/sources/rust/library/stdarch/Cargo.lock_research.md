# Research: sources/rust/library/stdarch/Cargo.lock

## Purpose
This generated Cargo lockfile pins the exact dependency graph used by the stdarch workspace. It is not intended for manual editing, but it is important for reproducible CI and local builds.

## Important APIs/Data Structures
- Lockfile format version: `version = 4`.
- Workspace packages represented include `core_arch`, `assert-instr-macro`, `intrinsic-test`, `stdarch-test`, `stdarch-verify`, `stdarch_examples`, and generator crates.
- External dependency families include parsing/proc macro crates (`syn`, `quote`, `proc-macro2`), CLI/logging crates (`clap`, `env_logger`), serialization/XML/YAML crates (`serde`, `quick-xml`, `serde_yaml`), testing crates (`quickcheck`, `rand`), parallelism (`rayon`), wasm tooling, and Windows support crates.

## Control Flow
The lockfile has no executable control flow. Cargo reads it to resolve package versions and checksums before building workspace members or running tests. Dependency arrays describe graph edges between package nodes.

## Dependencies
This file is the dependency source of truth for the workspace when using locked resolution. It depends on crates.io package metadata and checksums plus path workspace crates listed by name and version.

## Integration Points
The GitHub Actions workflow and CI scripts run cargo commands that consume this lockfile. `ci/run-docker.sh` and `ci/intrinsic-test-docker.sh` call `cargo generate-lockfile` before running in read-only Docker checkout mounts, which reinforces that a valid lockfile must exist for containerized operations.

## Risks
Manual edits can desynchronize checksums or graph entries, causing cargo failures. Large dependency updates can change generator, verification, or macro behavior even when source code is unchanged. Multiple versions of crates such as `rand`, `quick-xml`, `hashbrown`, `indexmap`, and `env_logger` appear, so dependency cleanup requires care to avoid breaking separate tools.

## Test/Build Signals
Any cargo build, test, doc, Miri, or generator command in the workflow validates that the lockfile can be parsed and resolved. `cargo generate-lockfile` in Docker scripts is a signal that the workspace must support deterministic lockfile generation even under read-only source mounts.
