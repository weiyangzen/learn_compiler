# Research: sources/rust/src/tools/clippy/clippy_lints/src/loops/while_let_loop.rs

## Purpose
This file implements `WHILE_LET_LOOP`, detecting `loop` bodies whose first operation is an `if let`, `match`, or `let ... else` that breaks on the nonmatching case and can be written as `while let`.

## Important APIs/Data Structures
The main API is `check(cx, expr, loop_block)`. Helpers include `is_simple_break_block`, `is_simple_break_expr`, `could_be_while_let`, and `is_trivial_assignment`.

## Control Flow
The check inspects the first statement or tail expression of a loop block. It recognizes `if let ... else { break }`, `let pat = init else { break }`, and two-arm `match` where the second arm breaks. Before suggesting, `could_be_while_let` rejects cases where trailing expressions plus ordered drops would change lifetimes. It then builds a placeholder body and may preserve a nontrivial inner assignment from the matched expression.

## Dependencies
It uses `higher::IfLet`, snippet utilities, ordered-drop checks, temporary-drop visitors, `peel_blocks`, HIR pattern/type structures, and diagnostics.

## Integration Points
`loops/mod.rs` calls this for plain `loop` expressions before `infinite_loop`. It reports `WHILE_LET_LOOP` from the loop lint module.

## Risks
Lifetime extension is a key semantic risk, so ordered-drop guards are important. Suggestions use placeholders because full body reconstruction is intentionally avoided. It only accepts simple unlabeled breaks.

## Test/Build Signals
Tests should include `if let`, `match`, `let else`, labeled breaks rejection, trailing expressions with drop-sensitive temporaries, explicit type annotations, trivial assignments, and indentation of suggestions.
