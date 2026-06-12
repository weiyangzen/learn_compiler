# Research: sources/rust/compiler/rustc_mir_build/Cargo.toml

## Purpose
This manifest defines the `rustc_mir_build` compiler crate, which lowers THIR/HIR-derived information into MIR. It declares the crate metadata and all local compiler-crate dependencies required for MIR construction.

## Important APIs/data structures
The package is named `rustc_mir_build`, has version `0.0.0`, and uses edition `2024`. Dependencies include compiler crates for ABI/layout, arenas, AST/HIR, data structures, diagnostics, indexing, inference, lint definitions, macros, middle IR, pattern analysis, session/span handling, trait selection, plus external crates `itertools`, `rustc_apfloat`, and `tracing`.

## Control flow
Cargo uses this file at build planning time. There is no runtime control flow, but the manifest controls which crates are available to all source files in `rustc_mir_build`.

## Dependencies
The dependency list reflects MIR building's position between front-end analysis and middle-end MIR consumers. `rustc_middle` supplies MIR, THIR, type context, and query APIs. `rustc_hir`, `rustc_ast`, and `rustc_pattern_analysis` support lowering source constructs. `rustc_infer` and `rustc_trait_selection` support type-driven lowering decisions. `rustc_session`, `rustc_errors`, and `rustc_span` support diagnostics and spans.

## Integration points
Changes here affect crate compilation, workspace dependency graph, and available APIs for the MIR builder modules. The tidy alphabetical markers indicate dependency ordering is checked by repository tooling.

## Risks
Adding dependencies can increase compiler build time and crate coupling. Removing or reordering dependencies may fail tidy or break modules that rely on those crates. Edition changes affect parsing and lint behavior for the crate itself.

## Test/build signals
Primary signals are `cargo check` or bootstrap failures for `rustc_mir_build`, tidy dependency-order failures, and compile errors in builder modules when dependencies are missing or version/path metadata is wrong.
