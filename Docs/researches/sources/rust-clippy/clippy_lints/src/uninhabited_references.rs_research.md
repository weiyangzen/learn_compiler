# Research: sources/rust-clippy/clippy_lints/src/uninhabited_references.rs

## Purpose
Defines `UNINHABITED_REFERENCES`, warning on references to uninhabited types when dereferenced or exposed as function returns.

## Important APIs/Data Structures
`UninhabitedReferences` implements `check_expr` and `check_fn`.

## Control Flow
Expression checking skips external macros, detects unary deref, asks the adjusted expression type whether it is privately uninhabited, and lints. Function checking skips closures/macros and lints explicit return types of `&T` where lowered `T` is privately uninhabited.

## Dependencies
Uses HIR function/expression/type forms, `lower_ty`, `is_privately_uninhabited`, and `span_lint`.

## Integration Points
Registered as a late lint pass over both expressions and function signatures.

## Risks
The return diagnostic is preventive: returning such a reference is not itself the dereference but exposes a safe-code UB hazard. Type privacy and uninhabited analysis depend on rustc semantics.

## Test/Build Signals
Test deref of `&!`/`&Infallible`, functions returning such references, closures ignored, inhabited refs, private uninhabited enums, and macro spans.
