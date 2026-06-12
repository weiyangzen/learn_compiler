# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/non_exhaustive_record_expr.rs

## Purpose
This small handler reports construction of a `#[non_exhaustive]` record struct from outside the defining crate.

## Important APIs/data structures
It consumes `hir::NonExhaustiveRecordExpr`, uses `DiagnosticsContext`, and constructs a `Diagnostic` with `DiagnosticCode::RustcHardError("E0639")` at `d.expr`.

## Control flow
The entry point directly converts the expression pointer into a syntax-node diagnostic and marks the diagnostic stable. There are no quick fixes because the legal repair depends on API design rather than a local syntax edit.

## Dependencies
The file depends only on the crate diagnostic types. The semantic decision that the struct is non-exhaustive and external has already been made before this handler runs.

## Integration points
The handler participates in the normal HIR diagnostic-to-IDE diagnostic bridge and emits a rustc-compatible hard error.

## Risks
Because there is no fix path, the main risk is range accuracy from `d.expr`. Any false positive or cross-crate classification error would originate upstream.

## Test/build signals
The test constructs a local library crate with a non-exhaustive public struct and a dependent main crate. It verifies local construction is accepted while external record construction reports the expected error.
