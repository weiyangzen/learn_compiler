# Research: sources/rust/src/tools/clippy/clippy_lints_internal/src/outer_expn_data_pass.rs

## Purpose
This late lint detects `SyntaxContext` chains written as `outer_expn().expn_data()` and suggests the shorter and faster `outer_expn_data()` method.

## Important APIs/Data Structures
The pass is `OuterExpnDataPass` for `OUTER_EXPN_EXPN_DATA`. Its main helper is `clippy_utils::method_calls(expr, 2)`, which extracts chained method names, arguments, and spans.

## Control Flow
`check_expr` exits early if the lint is allowed on the expression. It then reads a two-method call chain and looks for `[expn_data, outer_expn]`. It verifies the `outer_expn` call has no arguments and that the receiver type, after peeling references, matches `rustc_span::hygiene::SyntaxContext`. On success it replaces the chain tail with `outer_expn_data()`.

## Dependencies
The lint uses `internal_paths::SYNTAX_CONTEXT`, Clippy diagnostic helpers, method-chain extraction, HIR expression types, and rustc applicability.

## Integration Points
It is registered as a late pass in `lib.rs`. It supports internal performance/style consistency for code that handles macro expansion contexts.

## Risks
The suggestion covers `spans[1].with_hi(expr.span.hi())`, so incorrect method-chain span extraction could replace too much or too little text. Type checking prevents unrelated methods with the same names from being linted.

## Test/Build Signals
Tests should assert that only `SyntaxContext` receivers are linted, that allowed lint attributes are respected, and that the replacement compiles.
