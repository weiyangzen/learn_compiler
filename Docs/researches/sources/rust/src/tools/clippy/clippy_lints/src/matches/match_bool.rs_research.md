# Research: sources/rust/src/tools/clippy/clippy_lints/src/matches/match_bool.rs

## Purpose
Suggests replacing two-arm matches on boolean expressions with `if`/`else`.

## Important APIs/Data Structures
Exports `check(cx, scrutinee, arms, expr)`. It uses HIR arms, pattern expressions, `Sugg` for boolean negation/conjunction, and `expr_block` for branch formatting.

## Control Flow
The checker first confirms the scrutinee type is `bool`, there are exactly two arms, and no arm pattern contains bindings. It inspects the first arm's literal boolean pattern to build the test expression, negating the scrutinee for `false`. If the first arm has a guard, the guard is conjoined. Depending on whether branch bodies are unit expressions, it emits `if test { ... } else { ... }`, `if test { ... }`, or the negated single-branch form.

## Dependencies
Uses rustc type information, literal pattern parsing, unit-expression detection, source formatting helpers, and Clippy diagnostics.

## Integration Points
Called by the broader `matches` lint pass under `MATCH_BOOL`. It does not own match traversal itself.

## Risks
The lint avoids binding patterns but assumes the second arm is the complement in a two-arm boolean match. Guards and unit branches affect suggestion shape and must preserve behavior.

## Test/Build Signals
Tests should include true-first and false-first arms, guards, unit and non-unit branches, binding patterns that should not lint, non-bool scrutinees, and formatting of block expressions.
