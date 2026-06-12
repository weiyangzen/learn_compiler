# Research: sources/rust/library/profiler_builtins/Cargo.toml

## Purpose
This manifest defines the internal `profiler_builtins` crate that supplies Rust's profiler runtime support during standard library/compiler builds.

## Important APIs/Data Structures
The package is named `profiler_builtins`, versioned `0.0.0`, and uses edition 2024. Its library disables tests, benches, and docs, reflecting that it is a runtime support artifact rather than a normal public library. It has no Rust dependencies and a single pinned build dependency, `cc = "=1.2.0"`.

## Control Flow
Cargo reads this manifest, compiles `build.rs`, and then builds the `src/lib.rs` no-core runtime marker crate. The manifest itself does not expose features or target-specific dependency branches.

## Dependencies
The only declared dependency is the `cc` crate used by the build script to compile LLVM compiler-rt profiler sources. Pinning prevents unexpected breakage from `cargo update` in the compiler tree.

## Integration Points
This crate integrates with bootstrap and std builds when profile instrumentation runtime support is required. `build.rs` can either link a provided runtime archive or build the runtime from LLVM sources.

## Risks
The exact `cc` version is intentionally fixed; changing it can perturb compiler bootstrap behavior. Because library tests/docs are disabled, failures mostly surface at build/link time rather than via crate-local test execution.

## Test/Build Signals
Primary signals are Cargo build success, `build.rs` rerun/link output, and successful linking of instrumented artifacts. There are no manifest-level bench or test targets.
