# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/mismatched_array_pat_len.rs

## Purpose
This handler reports array patterns whose required element count does not match the matched array length.

## Important APIs/Data Structures
`mismatched_array_pat_len` consumes `hir::MismatchedArrayPatLen`, using `expected`, `found`, `has_rest`, and the pattern pointer.

## Control Flow
The handler chooses `E0528` and `at least` wording when the pattern contains `..`; otherwise it chooses `E0527`. It formats singular/plural element wording and emits a stable diagnostic at `d.pat`.

## Dependencies
It depends on crate diagnostic helpers and HIR array-pattern diagnostic data.

## Integration Points
HIR determines array length and pattern arity. This renderer provides rustc-compatible error-code selection and message text.

## Risks
Const-evaluated array lengths and rest-pattern semantics must be accurate in HIR. The handler itself has no fix or recovery behavior.

## Test/Build Signals
Tests cover too few elements, too many elements, rest patterns requiring too many elements, valid rest patterns, exact matches, and singular wording.
