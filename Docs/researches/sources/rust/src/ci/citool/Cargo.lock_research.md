# Research: sources/rust/src/ci/citool/Cargo.lock

## Purpose

This lockfile pins the exact dependency graph used by the standalone `citool` crate.

## Important APIs and Data Structures

Its important data structures are Cargo `[[package]]` entries with package names, versions, sources, checksums, and dependency lists. It records direct and transitive crates needed for clap parsing, Askama templates, HTTP requests, serde formats, diffs, snapshots, and build-helper metrics.

## Control Flow

Cargo resolves `Cargo.toml`, writes the locked graph here, and later reuses it for reproducible citool builds. Updates occur through Cargo dependency resolution rather than manual editing.

## Dependencies

It depends on crates.io package metadata and the citool manifest. The lockfile is consumed by Cargo whenever citool is built or tested independently.

## Integration Points

CI developers running citool get the same dependency versions across machines. The lockfile also documents the effective supply chain for the CI tool binary.

## Risks

Manual edits can corrupt resolution. Stale pins may miss dependency fixes, while accidental updates can change CLI behavior, template rendering, serialization, or HTTP behavior in CI infrastructure.

## Test and Build Signals

Signals are Cargo accepting the lockfile, no unexpected lockfile churn after `cargo check/test`, and reproducible citool builds using the pinned versions.
