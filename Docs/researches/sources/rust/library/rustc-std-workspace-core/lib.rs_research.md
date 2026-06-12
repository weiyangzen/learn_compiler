# Research: sources/rust/library/rustc-std-workspace-core/lib.rs

## Purpose
This no-core shim re-exports `core` and ensures `compiler_builtins` is present in dependent crate graphs.

## Important APIs/Data Structures
The file has `#![no_core]`, `pub use core::*`, and `use compiler_builtins as _;`. It declares no independent APIs beyond the `core` re-export.

## Control Flow
Compilation imports `core`, re-exports it wholesale, and keeps `compiler_builtins` referenced without binding a public name.

## Dependencies
The manifest supplies `core` and `compiler_builtins`. The file depends on compiler support for no-core crates.

## Integration Points
Downstream crates can depend on `rustc-std-workspace-core` while seeing `core` APIs. The hidden `compiler_builtins` import is important for link/runtime support during standard library builds.

## Risks
This crate must remain a transparent shim. Dropping the underscore import may remove `compiler_builtins` from the graph, while adding behavior could create circular or no-core issues.

## Test/Build Signals
Build graph correctness and bootstrap success are the key signals. No crate-local tests are configured.
