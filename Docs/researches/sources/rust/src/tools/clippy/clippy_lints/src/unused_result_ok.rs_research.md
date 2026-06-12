# Research: sources/rust/src/tools/clippy/clippy_lints/src/unused_result_ok.rs

## Purpose
This file implements `UNUSED_RESULT_OK`, a restriction lint that warns when `.ok()` is called as a semicolon statement on a `Result` solely to silence `#[must_use]`.

## Important APIs/Data Structures
- `UnusedResultOk` is a late lint pass.
- Detection is in `check_stmt`, matching `StmtKind::Semi` containing `ExprKind::MethodCall`.
- The suggestion rewrites `expr.ok();` into `let _ = expr;`.

## Control Flow
For each semicolon statement, the lint checks for a no-argument method call named `ok` whose receiver type is the `Result` diagnostic item and whose span is not external macro code. It builds a snippet for the receiver in the expression's context and emits a maybe-incorrect suggestion because context-sensitive formatting can be imperfect.

## Dependencies
It depends on Clippy diagnostics and source-snippet utilities, rustc HIR statements/expressions, type checking, and `sym::Result`/`sym::ok`.

## Integration Points
The lint is registered as a late pass and uses typeck results rather than path-only matching, so inherent or trait method ambiguity is resolved by receiver type.

## Risks
The lint only handles standalone semicolon statements; `.ok()` values used in expressions are intentionally outside scope. Suggestion quality depends on snippet recovery and may be only maybe-correct around macros or unusual formatting.

## Test/Build Signals
Tests should include standalone `Result::ok`, `.ok()` used as an expression, non-`Result` `ok` methods, and macro contexts. A build break would likely be from HIR method-call shape or diagnostic symbol changes.
