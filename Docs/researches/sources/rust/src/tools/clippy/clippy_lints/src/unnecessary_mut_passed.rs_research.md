# Research: sources/rust/src/tools/clippy/clippy_lints/src/unnecessary_mut_passed.rs

## Purpose
This lint detects call arguments written as mutable references when the called function or method parameter only requires an immutable reference or raw pointer.

## Important APIs/Data Structures
The pass is `UnnecessaryMutPassed`. The helper `check_arguments(cx, arguments, type_definition, name, fn_kind)` compares each argument expression against the corresponding parameter type.

## Control Flow
`check_expr` skips macro expansions, resolves function calls and method calls to their function types, then passes argument iterators into `check_arguments`. The helper inspects function signatures and when a parameter is immutable reference/raw pointer but the argument is `&mut expr`, it computes the span covering `mut` and suggests removing it.

## Dependencies
It depends on rustc type checking, method `type_dependent_def_id`, instantiated method types, source text span operations, and Clippy diagnostics.

## Integration Points
This standalone `LateLintPass` runs on call expressions and method-call expressions. It includes method receivers in the argument stream for method calls.

## Risks
Span computation searches source text between the argument and inner expression, so unusual formatting or macro spans can suppress the suggestion. The lint only handles explicit `&mut` at the call site, not mutable bindings passed by coercion.

## Test/Build Signals
Tests should cover function calls, methods, receiver handling, immutable reference and raw pointer parameters, parentheses around `&mut`, macro spans, and arguments where `mut` is already absent. Build risk is low to moderate around function type APIs.
