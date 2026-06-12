# Research: sources/rust/src/tools/clippy/clippy_lints/src/returns/let_and_return.rs

## Purpose
Implements the `LET_AND_RETURN` check for blocks ending in `let x = expr; x`, suggesting returning the initializer directly.

## Important APIs/Data Structures
`check_block` performs the main recognition. `last_statement_borrows` scans initializer expressions for function outputs containing non-static lifetimes, used to avoid pre-2024 borrow-temporary issues.

## Control Flow
The check requires a final block expression, a preceding `let` with no type/else/attrs, a simple binding, and final expression resolving to that binding. It skips macros, ensures no non-whitespace between spans, handles edition borrow rules, and produces a multipart suggestion removing the `let` and replacing the final local use.

## Dependencies
Uses Clippy source snippets, binary parenthesization, expression traversal, function signature lookup, edition checks, and rustc HIR block/statement nodes.

## Integration Points
Called from `returns/mod.rs` inside the combined `Return` lint pass. It emits under `LET_AND_RETURN`.

## Risks
Removing a binding can alter temporary lifetime or adjustment behavior. The implementation accounts for borrow-returning functions, binary expressions needing parentheses, and final-expression adjustments.

## Test/Build Signals
Tests should cover simple cases, binary initializers, adjusted final expressions, comments/whitespace between statements, attributes, type annotations, `let else`, macros, and Rust 2024 lifetime behavior.
