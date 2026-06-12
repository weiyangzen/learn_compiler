# Research: sources/rust/src/tools/clippy/clippy_lints/src/returns/needless_return.rs

## Purpose
Implements `NEEDLESS_RETURN`, removing explicit `return` statements in final positions where an expression would suffice.

## Important APIs/Data Structures
`RetReplacement` models replacement forms: empty, block, unit, parenthesized expression, or expression. Helpers include `check_block_return`, `check_final_expr`, `emit_return_lint`, and `extend_span_to_previous_non_ws`.

## Control Flow
`check_fn` dispatches differently for closures and item/method functions. The recursive block/final-expression logic descends through final blocks, if/else branches, and normal matches, carrying semicolon spans that must be removed. It skips `do yeet` desugaring, leaking droppable temporaries, proc macros, and most attributed returns except relevant `#[expect]`.

## Dependencies
Uses rustc HIR expression kinds, type information for match arm unit handling, source snippets, cfg span checks, semicolon discovery, lifetime/drop helpers, and lint-level attribute parsing.

## Integration Points
Called by `returns/mod.rs` and emits under `NEEDLESS_RETURN`. It has special handling for `#[expect(clippy::needless_return)]`, style/all/warnings expectations, so lint grouping changes require tests.

## Risks
Removing `return` can change temporary lifetimes, semicolon parsing, never-to-any coercions, attributes, and closure return behavior. The code contains several conservative exclusions for these cases.

## Test/Build Signals
Tests should cover final returns in functions/closures, return without value, if/match arms, semicolon removal, binary expressions, `do yeet`, cfg near closing braces, droppable temporaries, attributes/expectations, and proc macros.
