# Research: sources/rust/src/tools/clippy/clippy_lints/src/loops/single_element_loop.rs

## Purpose
This file implements `SINGLE_ELEMENT_LOOP`, warning when a `for` loop iterates over an array literal with exactly one element.

## Important APIs/Data Structures
The main API is `check(cx, pat, arg, body, expr)`. It recognizes borrowed arrays, mutable borrowed arrays, `.iter()`, `.iter_mut()`, `.into_iter()`, and edition-2021 array-by-value loops.

## Control Flow
The check extracts the single array element and a binding prefix such as `&` or `&mut`. It requires a block body with at least one statement and no break/continue. For ordinary expressions it suggests replacing the loop with a block containing a `let` binding followed by the loop body. If the single element is itself a range literal, it instead warns that the author may have meant to iterate over the range.

## Dependencies
It uses HIR expression matching, edition checks, `contains_break_or_continue`, precedence/range helpers, indentation/snippet utilities, and `span_lint_and_sugg`.

## Integration Points
Called by `Loops::check_for_loop`. It reports the lint declared in `loops/mod.rs`.

## Risks
The rewrite must preserve reference prefixes and expression precedence. It avoids loops with break/continue because a direct block would not preserve loop control behavior.

## Test/Build Signals
Tests should include borrowed, mutable borrowed, iter, iter_mut, into_iter, edition-sensitive array loops, range literals, or-patterns, body indentation, and break/continue rejection.
