# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/Cargo.toml

## Purpose
This manifest defines the top-level `rust-analyzer` crate, including the library, the `rust-analyzer` binary, dependencies for LSP service and batch CLI tools, allocator features, and integration-test dependencies.

## Important APIs/Data Structures
The manifest disables autobins and explicitly maps the `rust-analyzer` binary to `src/bin/main.rs`. Feature flags include `jemalloc`, `mimalloc` through optional dependencies, `force-always-assert`, `in-rust-tree`, and `dhat`. The dependency list exposes major integration surfaces: LSP (`lsp-server`, `lsp-types`), indexing (`scip`), project loading (`cargo_metadata`, `project-model`, `load-cargo`), IDE/HIR crates, tracing, VFS, and process handling.

## Control Flow
Cargo uses this manifest to compile both the reusable library and the main binary. Feature selection controls allocator setup in `main.rs`, rustc-private support when built in the Rust tree, and optional profiling support.

## Dependencies
The crate depends heavily on workspace crates such as `hir`, `ide`, `ide-db`, `load-cargo`, `project-model`, `syntax`, and `vfs`. External dependencies include `lsp-types`, `lsp-server`, `xflags`, `rayon`, `walkdir`, `process-wrap`, `scip`, and tracing crates.

## Integration Points
This crate is the executable facade for rust-analyzer's language server and batch commands. It ties together workspace library crates, optional allocators, build metadata from `build.rs`, and command-line grammar from `cli/flags.rs`.

## Risks
Because this manifest sits at the top of the rust-analyzer stack, dependency changes can have wide compile-time and runtime impact. The exact `lsp-types = "=0.95.0"` pin suggests protocol compatibility sensitivity. Optional allocator and in-tree features can alter behavior between build configurations.

## Test/Build Signals
`doctest = false` keeps validation in normal tests and integration tests. Dev dependencies such as `expect-test`, `test-utils`, `test-fixture`, and `syntax-bridge` indicate substantial snapshot and fixture-based test coverage elsewhere in the crate.
