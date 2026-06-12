# Research: sources/rust/src/tools/clippy/clippy_lints/src/manual_assert.rs

## Purpose
This file implements `MANUAL_ASSERT`, detecting `if condition { panic!(...) }` statements that can be written as `assert!(!condition, ...)`.

## Important APIs/Data Structures
The pass is `ManualAssert`. It uses `higher::If`, `root_macro_call`, `is_panic`, and snippet/comment helpers to reconstruct an assertion replacement.

## Control Flow
`check_expr` matches an `if` without `else`, rejects `let` conditions, macro-expanded outer expressions, multiline conditions, and `else if` clauses. It peels the then block, requires the body to be a panic macro call, extracts the panic macro arguments, negates the condition with `Sugg`, preserves comments, and adds a semicolon when the original `if` is a statement.

## Dependencies
It depends on macro-call identification, panic detection, source-map snippets, indentation/reindentation, parent-statement detection, and diagnostic suggestions.

## Integration Points
Standalone declared lint pass. It is independent of `manual_assert_eq`, which works on existing assert macros.

## Risks
Source reconstruction is fragile for unusual formatting, comments, macro spans, and multiline conditions. The lint avoids `else if` to prevent unhelpful reshaping.

## Test/Build Signals
Tests should include plain panic, panic messages/format args, comments, semicolon and expression positions, multiline conditions, `if let` rejection, `else if` rejection, and macro-expanded code.
