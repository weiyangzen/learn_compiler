# Research: sources/rust-clippy/clippy_lints/src/unused_unit.rs

## Purpose
Implements the `UNUSED_UNIT` style lint, removing redundant unit return types and unit expressions from functions, trait function sugar, `return`, `break`, and block tails.

## Important APIs/Data Structures
`UnusedUnit` has both late and early pass implementations. Helpers include `is_unit_ty`, `get_def`, and `lint_unneeded_unit_return`, which computes the span around `-> ()` using source-text helpers.

## Control Flow
The late pass checks function return types while skipping closures and Rust 2024 never-type fallback cases, checks `return ()` and `break ()`, and checks `Fn(...) -> ()` trait constraints. The early pass catches final AST `()` expressions in blocks that can disappear after macro expansion.

## Dependencies
Depends on `clippy_utils` unit/never expression utilities and source-span helpers, rustc AST/HIR function and trait-ref nodes, editions, spans, and diagnostic suggestions.

## Integration Points
Combines early and late linting under one lint pass to handle both raw syntax and typed HIR cases. It is sensitive to macro expansion contexts to avoid editing generated code.

## Risks
Return-type span recovery can be MaybeIncorrect when source text is unavailable. Closure and edition exceptions are important to avoid semantic changes, especially around inference and never-type fallback.

## Test/Build Signals
Tests should cover functions, methods, closures, trait object/function sugar, `return`, `break`, macro-origin unit expressions, comments, and Rust 2024 never fallback. Build signals include both early and late lint API compatibility.
