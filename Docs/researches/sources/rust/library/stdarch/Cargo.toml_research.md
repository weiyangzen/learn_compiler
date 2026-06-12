# Research: sources/rust/library/stdarch/Cargo.toml

## Purpose
This file defines the stdarch Cargo workspace and shared release/bench profile settings.

## Important APIs/Data Structures
- `[workspace] resolver = "3"` uses the modern Cargo feature resolver.
- Workspace members are all crates under `crates/*` plus `examples`.
- Excluded paths are `crates/wasm-assert-instr-tests` and `rust_programs`.
- Release and bench profiles enable debug info, optimization level 3, and incremental compilation.

## Control Flow
There is no runtime flow. Cargo uses this manifest to discover workspace members and apply profile configuration to workspace builds.

## Dependencies
The file depends on the directory layout under `crates`, `examples`, and excluded paths. It does not list package dependencies directly; member manifests define those.

## Integration Points
The CI workflow and scripts run cargo commands from the workspace root and rely on this file for membership resolution. `ci/run.sh` separately tests `crates/core_arch/Cargo.toml`, `examples/Cargo.toml`, and `rust_programs/Cargo.toml`, so the workspace intentionally excludes some auxiliary test programs while still using them from scripts.

## Risks
Adding a crate under `crates/*` automatically enrolls it in the workspace unless excluded. Changing resolver or profile settings can affect feature unification, test behavior, code generation, and instruction assertion stability.

## Test/Build Signals
`cargo fmt --all`, generator cargo runs, workspace lockfile generation, and any root-level cargo command validate this manifest. Profile-specific CI matrix entries exercise both `dev` and `release` behavior.
