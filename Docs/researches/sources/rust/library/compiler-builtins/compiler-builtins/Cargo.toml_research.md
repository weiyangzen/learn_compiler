# Research: sources/rust/library/compiler-builtins/compiler-builtins/Cargo.toml

## Purpose
This manifest defines the in-tree `compiler_builtins` crate used by rust-lang/rust as the compiler runtime intrinsic provider.

## Important APIs/Data Structures
Key package metadata includes version `0.1.160`, `links = "compiler-rt"`, edition 2024, and `publish = false`. The library disables benches, doctests, tests, and public docs. Features include `arch`, `c`, `compiler-builtins`, `mem`, `unmangled-names`, and `unstable-public-internals`.

## Control Flow
Cargo feature resolution controls whether architecture-specific routines are enabled, compiler-rt C code is built through optional `cc`, stable Rust `core` integration is enabled, and unmangled runtime symbols are emitted.

## Dependencies
Runtime dependency `core` is optional and path-based. Build dependency `cc` is optional and only activated by feature `c`.

## Integration Points
The comments state this manifest must stay in sync with `../builtins-shim/Cargo.toml`; this file is used in-tree by rust-lang/rust. `build.rs` consumes feature state to emit cfgs and link compiler-rt sources.

## Risks
Feature misconfiguration can create duplicate runtime symbols, omit required memory intrinsics, or expose internal APIs unintentionally. Version and feature drift from the shim manifest can break out-of-tree testing.

## Test/Build Signals
`ci/run.sh` exercises this manifest through `builtins-test`, `symbol-check`, and `builtins-test-intrinsics` under multiple feature combinations.
