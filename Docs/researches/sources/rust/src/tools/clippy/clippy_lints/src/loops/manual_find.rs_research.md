# Research: sources/rust/src/tools/clippy/clippy_lints/src/loops/manual_find.rs

## Purpose
This file detects a specific manual `Iterator::find` pattern: a `for` loop that returns `Some(item)` from an `if` branch and is followed by a final `None` return from the containing function.

## Important APIs/Data Structures
The main API is `check(cx, pat, arg, body, span, expr)`. Helpers are `get_binding`, which requires a single non-ref binding in the loop pattern, and `last_stmt_and_ret`, which verifies that the loop is the final relevant statement before a `None` return in a function body.

## Control Flow
The check peels the loop body and matches `if cond { return Some(binding); }` without an `else`. It confirms the returned value is the loop binding, avoids conditions containing return/break/continue macros, and then builds a replacement based on `make_iterator_snippet`. It adds `.map(...)` when the loop pattern destructures, chooses `find(|&x| ...)` when the returned type is `Copy`, and adjusts applicability when dereferencing may be needed.

## Dependencies
It depends on `higher::If`, Option constructor resolution, snippet generation, trait checks for `Copy`, `contains_return_break_continue_macro`, `MaybeQPath`/`MaybeResPath`, and `peel_blocks_with_stmt`.

## Integration Points
`loops/mod.rs` invokes this after other for-loop checks. It reuses `loops::utils::make_iterator_snippet` and reports through the `MANUAL_FIND` lint declared in the loop module.

## Risks
The lint recognizes only function-tail `None` patterns, so many valid manual finds are false negatives. Suggestion correctness depends on binding/reference shape, `Copy`, adjustments, and absence of side effects in conditions.

## Test/Build Signals
Tests should cover simple binding, reference binding, tuple/destructuring patterns, non-`Copy` types, explicit `return None;`, tail `None`, macros in conditions, and functions where the loop is not the final statement.
