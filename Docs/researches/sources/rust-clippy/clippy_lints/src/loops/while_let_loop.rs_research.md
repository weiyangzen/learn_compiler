# Research: sources/rust-clippy/clippy_lints/src/loops/while_let_loop.rs

## Purpose
This file implements `WHILE_LET_LOOP`, detecting `loop` constructs that can be written more directly as `while let`.

## Important APIs/data structures
The entry point is `check(cx, expr, loop_block)`. It recognizes three shapes: an initial `if let ... else { break }`, a `let PAT = EXPR else { break }`, and a two-arm `match` where the second arm simply breaks. Helpers include `is_simple_break_block`, `is_simple_break_expr`, `could_be_while_let`, and `is_trivial_assignment`.

## Control flow
The checker extracts the loop's first statement or expression and whether there are trailing expressions in the body. It pattern matches the supported `if let`, `let else`, and `match` forms. `could_be_while_let` rejects transformations that would extend the lifetime of ordered-drop temporaries when trailing loop body expressions exist. It then emits a placeholder suggestion using `while let PAT = EXPR { .. }`, optionally preserving an inner `let` assignment when the original loop introduced a distinct binding or explicit type.

## Dependencies
The module depends on Clippy higher-level HIR parsers, ordered-drop analysis, temporary lifetime analysis, source snippets and indentation, and HIR pattern/type matching.

## Integration points
`loops/mod.rs` calls this for explicit `loop` expressions with `LoopSource::Loop`, alongside empty and infinite loop checks.

## Risks
Changing to `while let` can extend temporary lifetimes, so the ordered-drop guard is essential. Suggestions use placeholders for body content because reconstructing arbitrary loop bodies is brittle. Only simple unlabeled breaks are accepted.

## Test/build signals
Tests should cover if-let, let-else, match forms, labeled breaks rejected, trailing expressions with ordered-drop temporaries, trivial assignments, explicit type annotations, comments and indentation, and placeholder suggestions.
