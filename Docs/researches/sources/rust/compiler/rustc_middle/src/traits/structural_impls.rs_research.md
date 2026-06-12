# Research: sources/rust/compiler/rustc_middle/src/traits/structural_impls.rs

## Purpose

`traits/structural_impls.rs` contains manual structural implementations for trait-resolution data types. In this subset it provides custom `Debug` formatting for implementation-source structures.

## Important APIs/Data Structures

The file implements `fmt::Debug` for `traits::ImplSource<'tcx, N>` and `traits::ImplSourceUserDefinedData<'tcx, N>` where nested obligations implement `Debug`.

## Control Flow

Formatting dispatches by `ImplSource` variant. User-defined sources delegate to the user-defined data formatter; builtin and param sources print their source and nested obligations. User-defined data prints the impl `DefId`, generic args, and nested obligations in a compact structured form.

## Dependencies

It depends only on `std::fmt` and the parent `traits` module definitions.

## Integration Points

The implementations are used by diagnostics, debug logs, assertions, and tests that print trait selection results or codegen impl sources.

## Risks

Formatting must stay aligned with `ImplSource` fields. Adding a variant or changing fields requires updating this file. Because it is diagnostic/debug output, semantic risk is low, but poor formatting can make trait-resolution debugging harder.

## Test/Build Signals

Build signals are exhaustive match compilation when `ImplSource` changes. Test signals are debug-output expectations in trait solver logs or unit/UI tests that rely on stable readable formatting.
