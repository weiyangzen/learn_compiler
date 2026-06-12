# Research: sources/rust/src/tools/rust-analyzer/Cargo.lock

## Purpose
`Cargo.lock` pins the exact dependency graph for the rust-analyzer workspace. It records registry package versions, checksums, local workspace package dependency edges, and lockfile format version 4 so builds are reproducible.

## Important APIs/Data Structures
The lockfile consists of repeated `[[package]]` tables with `name`, `version`, optional `source`, `checksum`, and `dependencies`. This snapshot contains 374 package entries. Local packages such as `base-db`, `cfg`, `edition`, and `hir-def` are represented with version `0.0.0` and dependency arrays rather than registry checksums.

## Control Flow
Cargo reads this file during resolution. For normal builds with an existing lockfile, Cargo selects the pinned versions instead of resolving the newest compatible versions from `Cargo.toml`. If manifests change, Cargo may update affected package entries and transitive dependencies.

## Dependencies
The file mirrors dependencies declared in the root workspace and member manifests. Examples visible in this subset include `base-db` depending on `cfg`, `dashmap`, `salsa`, `span`, `syntax`, `vfs`, and related crates; `cfg` depending on `intern`, optional `syntax` and `tt`; and `hir-def` depending on `base-db`, `cfg`, `hir-expand`, `syntax`, `tt`, and analysis support crates.

## Integration Points
It is consumed by Cargo commands from `.vscode/tasks.json`, CI, local testing, and any `cargo metadata` or build tooling. It ties workspace dependency declarations to concrete registry artifacts through checksums.

## Risks
Manual edits are risky because the file is generated and checksum-sensitive. Lockfile drift can change analyzer behavior or test results even when source code is unchanged. Version skew between `Cargo.toml` workspace dependencies and lock entries should be resolved by Cargo rather than hand editing.

## Test/Build Signals
`cargo build --package rust-analyzer`, `cargo test -p cfg`, and `cargo test -p base-db` implicitly validate that the lockfile resolves. A successful locked build confirms all pinned registry checksums, package names, and versions are coherent.
