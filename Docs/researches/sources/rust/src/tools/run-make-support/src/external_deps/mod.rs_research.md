# Research: sources/rust/src/tools/run-make-support/src/external_deps/mod.rs

## Purpose
This module namespaces wrappers for external tools assumed to be available in the run-make test environment.

## Important APIs/Data Structures
It declares submodules for `c_build`, `c_cxx_compiler`, `cargo`, `clang`, `htmldocck`, `llvm`, `python`, `rustc`, and `rustdoc`.

## Control Flow
There is no executable control flow; it defines module organization.

## Dependencies
It depends on sibling source files only.

## Integration Points
`lib.rs` re-exports selected APIs from these modules so tests can invoke compilers, Cargo, LLVM tools, Python, rustc, and rustdoc uniformly.

## Risks
As a shared namespace, adding/removing modules changes public crate structure and may affect test imports.

## Test/Build Signals
Crate compilation validates that all declared modules exist and build.
