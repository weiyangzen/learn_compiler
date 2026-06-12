# Research: sources/rust/src/tools/clippy/clippy_lints/src/functions/misnamed_getters.rs

## Purpose
Implements the helper for `MISNAMED_GETTERS`, detecting getter methods whose name suggests one field but whose body returns a different same-typed field.

## Important APIs/Data Structures
`check_fn` analyzes late HIR function data for methods. It uses `FnKind`, `FnDecl`, `Body`, implicit self kind, expression kinds, type adjustments, and ADT field metadata.

## Control Flow
The helper requires a method taking only self. It normalizes method names by stripping `_mut` for mutable-reference receivers and `_unchecked` for unsafe methods. It accepts bodies that are a simple block, optionally containing a user unsafe block, returning either a field or reference to a field. If the returned field name differs from the getter name, it searches the receiver's adjusted ADT fields for both names and suggests the getter-named field when their types match.

## Dependencies
Uses rustc HIR/typeck data, field type queries, snippet extraction, diagnostics, and the parent lint declaration.

## Integration Points
Called by the parent functions lint pass during late function checks.

## Risks
Only very simple getter bodies are handled. Comments note possible false positives when the correct field is reachable through deeper autoderef than the used field.

## Test/Build Signals
Tests should cover immutable/mutable getters, `_mut`, unsafe `_unchecked`, references and direct fields, unsafe blocks, tuple fields, same/different field types, adjusted receiver types, and non-simple method bodies.
