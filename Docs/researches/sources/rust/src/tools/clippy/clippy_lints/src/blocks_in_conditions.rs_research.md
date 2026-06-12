# Research: sources/rust/src/tools/clippy/clippy_lints/src/blocks_in_conditions.rs

## Purpose
This file implements `BLOCKS_IN_CONDITIONS`, warning on unnecessary or complex blocks in `if` conditions and `match` scrutinees.

## Important APIs/Data Structures
The pass is declared with `declare_lint_pass!(BlocksInConditions => [BLOCKS_IN_CONDITIONS])`. `BRACED_EXPR_MESSAGE` is the diagnostic text for single-expression block conditions.

## Control Flow
`check_expr` skips external macros, extracts either an `if` condition or normal `match` scrutinee, and then inspects block conditions. Empty-statement blocks with a tail expression are suggested as the bare expression unless they contain `return`. Blocks with statements are suggested as a prior `let res = ...; if/match res` binding.

## Dependencies
It depends on Clippy diagnostics, source snippets, `contains_return`, higher-level HIR `if` extraction, proc-macro filtering, rustc HIR block/match APIs, and applicability.

## Integration Points
The lint runs as a late pass and relies on HIR condition extraction helpers from `clippy_utils`.

## Risks
Moving complex blocks out of conditions can alter temporary lifetimes or readability, though suggestions try to preserve semantics. Macro/proc-macro contexts and explicit returns are skipped to reduce bad suggestions.

## Test/Build Signals
Tests should cover simple braced expressions, blocks with statements, match scrutinees, returns inside blocks, macro contexts, comments/source snippets, and applicability levels.
