# Research: sources/rust/compiler/rustc_lint/src/noop_method_call.rs

## Purpose

`noop_method_call.rs` implements two late lints: `noop_method_call` and `suspicious_double_ref_op`. They detect calls such as `.clone()`, `.borrow()`, or `.deref()` that resolve through blanket reference implementations and either do nothing or only peel one layer of reference unexpectedly.

## Important APIs and Data Structures

The pass is `NoopMethodCall`. It inspects `ExprKind::MethodCall`, resolves the associated function and trait, normalizes node args, and resolves the concrete `ty::Instance`. It checks diagnostic names for `Borrow`, `Clone`, `Deref`, and noop method instances. Diagnostics are `NoopMethodCallDiag`, `SuspiciousDoubleRefCloneDiag`, and `SuspiciousDoubleRefDerefDiag`.

## Control Flow

`check_expr` filters to non-expanded method calls. It resolves the method to an associated function, finds the trait, and ignores traits other than Borrow/Clone/Deref. It resolves the instance and confirms the compiler-marked noop diagnostic item. It rejects calls involving overloaded deref adjustments. If receiver type equals expression type, it emits the noop lint and optionally suggests deriving `Clone` for ADTs. If the call changes from `&&T` to `&T`, it emits suspicious double-ref diagnostics for clone or deref, but permits borrow.

## Dependencies

Dependencies include HIR expressions, type-dependent method resolution, trait and diagnostic symbols, adjustment data, and type normalization.

## Integration Points

The pass runs after type checking and relies on diagnostic names assigned to standard trait methods and noop implementations.

## Risks

Resolution and adjustment details are subtle; overloaded deref suppression prevents false positives. Diagnostic-name drift would disable detection. Suggesting `Clone` derive is only approximate.

## Test/Build Signals

Build validates method-resolution APIs. UI tests should cover `&T.clone()`, `&&T.clone()`, `.deref()`, `.borrow()`, overloaded deref types, macro-expanded calls, and ADT derive suggestions.
