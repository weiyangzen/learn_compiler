# Research: sources/rust/compiler/rustc_traits/Cargo.toml

## Purpose
This manifest defines the `rustc_traits` compiler crate. The crate hosts query provider implementations for trait-related operations that are separate from the main selection engine.

## Important APIs/Data Structures
The manifest declares package metadata with edition 2024 and dependencies on `rustc_data_structures`, `rustc_infer`, `rustc_middle`, `rustc_span`, `rustc_trait_selection`, and `tracing`.

## Control Flow
Cargo loads this crate as part of the rustc workspace. The dependency list makes the crate able to instantiate inference contexts, call trait-selection internals, allocate query outputs in `TyCtxt`, and emit tracing.

## Dependencies
The crate depends directly on compiler internals rather than optional features. `rustc_trait_selection` supplies core algorithms; `rustc_middle` supplies query types and providers; `rustc_infer` supplies canonical query execution.

## Integration Points
The manifest enables `rustc_traits/src/lib.rs` to compile as the provider crate registered into rustc's query system. Tidy alphabetical comments indicate dependency ordering is checked by rustc repository tooling.

## Risks
Dependency churn in compiler crates can break bootstrapping if the manifest is not updated with matching path dependencies. Adding non-tidy dependencies or optional features without wiring can fail tidy or stage builds.

## Test/Build Signals
Build signals are workspace compilation of `rustc_traits`, tidy checks for dependency ordering, and successful query provider linkage from `rustc_interface` or equivalent rustc driver setup.
