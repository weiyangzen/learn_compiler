# Research: sources/rust/compiler/rustc_const_eval/Cargo.toml

## Purpose
This manifest defines the `rustc_const_eval` compiler crate, which implements const evaluation and const-checking support.

## Important APIs/data structures
The package metadata sets `name = "rustc_const_eval"`, `version = "0.0.0"`, and `edition = "2024"`. Dependencies include compiler crates for ABI, AST/HIR, middle IR, MIR dataflow, inference, trait selection, session, spans, targets, errors, macros, data structures, and external crates `either`, `rustc_apfloat`, and `tracing`.

## Control flow
Cargo uses this manifest to compile the crate and resolve local path dependencies under `compiler/`. There is no runtime logic in the file.

## Dependencies
The dependency list shows that const evaluation/checking integrates with MIR (`rustc_middle`, `rustc_mir_dataflow`), type/trait systems (`rustc_infer`, `rustc_trait_selection`), diagnostics (`rustc_errors`), HIR/AST, ABI/target data, and tracing.

## Integration points
The crate participates in the rustc workspace and provides functionality consumed by the compiler driver and query system. The tidy alphabetical markers indicate dependency ordering is checked by repository tooling.

## Risks
Adding dependencies can affect compiler bootstrap time and dependency layering. Misordered dependencies can fail tidy. Edition changes affect parsing and lint behavior across the crate.

## Test/build signals
Signals include `cargo check`/bootstrap for `rustc_const_eval`, tidy dependency-order checks, and compiler test suites for const eval/checking.
