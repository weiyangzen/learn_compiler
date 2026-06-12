# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/parenthesized_generic_args_without_fn_trait.rs

## Purpose
This handler reports use of `Trait(A, B) -> C` parenthesized generic syntax on types or traits other than `Fn`-family traits.

## Important APIs/data structures
It consumes `hir::ParenthesizedGenericArgsWithoutFnTrait`, emits `DiagnosticCode::RustcHardError("E0214")`, and points at `d.args`.

## Control flow
The entry point directly creates a stable diagnostic with the fixed message "parenthesized type parameters may only be used with a `Fn` trait". It does not inspect syntax beyond converting the HIR pointer to a diagnostic range.

## Dependencies
Only crate-level diagnostic types are used. Trait-kind classification is performed by upstream HIR diagnostics.

## Integration points
The diagnostic mirrors rustc error `E0214` and is delivered through the standard diagnostics handler registry.

## Risks
The handler has no fix and no local validation, so correctness depends on upstream detection and range selection. Async `Fn` trait syntax is intentionally accepted in tests, so upstream logic must distinguish those paths.

## Test/build signals
Tests verify that `Fn`, `FnMut`, `FnOnce`, and async function traits accept parenthesized parameters, while struct, enum, and type alias uses report the diagnostic.
