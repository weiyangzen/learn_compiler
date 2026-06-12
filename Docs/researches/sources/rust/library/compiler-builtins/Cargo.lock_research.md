# Research: sources/rust/library/compiler-builtins/Cargo.lock

## Purpose

This lockfile pins the exact dependency graph for the `compiler-builtins` workspace. It makes CI, benchmarking, test generation, libm validation, and release automation reproducible across machines.

## Important APIs/Data Structures

The file uses Cargo lockfile format version 3. Each `[[package]]` entry records a package name, version, registry source when applicable, checksum, and dependency list. Local workspace packages include `compiler_builtins`, `builtins-test`, `api-list-common`, and other crates declared in the workspace, while registry packages include test, CLI, benchmarking, random, math, and serialization dependencies such as `criterion`, `gungraun`, `rand`, `rug`, `rustc_apfloat`, `cc`, `clap`, `object`, and `serde_json`.

## Control Flow

There is no executable control flow. Cargo resolves manifests against this file when building with `--locked` behavior or normal workspace operations that honor the existing lockfile. Changes are produced by Cargo dependency resolution rather than manual program logic.

## Dependencies

The lockfile depends on the workspace manifests and crates.io index metadata. It also records transitive dependencies needed by benchmark harnesses, libm tests, code-generation utilities, compiler-rt C compilation, and command-line tools.

## Integration Points

It integrates with the root `Cargo.toml`, member crate manifests, CI cache keys, release automation, and any reproducible benchmark comparisons. Because `compiler-builtins` is used by rustc, dependency changes must be interpreted alongside workspace membership and feature selection.

## Risks

Risks include stale lock entries after manifest edits, accidental broad dependency upgrades, checksum/source changes, and benchmark noise from version drift. Lockfile churn can also mask meaningful dependency changes during review.

## Test/Build Signals

Successful `cargo test`, `cargo clippy`, `cargo bench`, and CI target builds using the workspace indicate the lockfile is coherent with manifests. `cargo metadata` or a normal Cargo build would fail if the lockfile references incompatible or missing packages.
