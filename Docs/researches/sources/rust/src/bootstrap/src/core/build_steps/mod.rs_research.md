# Research: sources/rust/src/bootstrap/src/core/build_steps/mod.rs

## Purpose
This file is the module registry for bootstrap build steps. It declares the submodules that implement check, clean, compile, dist, docs, formatting, native dependencies, install, test, tool, and run behavior.

## Important APIs/Data Structures
There are no local functions or data structures. The important API is the set of `pub(crate) mod` declarations: `check`, `clean`, `clippy`, `compile`, `dist`, `doc`, `format`, `gcc`, `install`, `llvm`, `perf`, `run`, `setup`, `synthetic_targets`, `test`, `tool`, `toolstate`, and `vendor`.

## Control Flow
The file has no executable control flow. Rust module resolution loads sibling files and directories so other bootstrap code can refer to them through `crate::core::build_steps::<module>`.

## Dependencies
Dependencies are purely structural: each declared submodule must exist and compile. The file itself depends only on Rust's module system.

## Integration Points
This registry is the integration point that makes all build-step modules visible inside the bootstrap crate. Adding a new step module requires adding a declaration here before other code can import it through `core::build_steps`.

## Risks
Removing or renaming a declaration breaks imports elsewhere in bootstrap. Adding declarations without corresponding files breaks compilation. Because this file only exposes modules, it does not validate that steps are registered with the builder or reachable from command-line paths.

## Test/Build Signals
`cargo check` or any bootstrap crate build is the relevant signal. Module resolution errors identify missing or stale declarations immediately.
