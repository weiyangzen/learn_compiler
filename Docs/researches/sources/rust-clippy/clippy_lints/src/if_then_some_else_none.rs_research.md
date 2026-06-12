# Research: sources/rust-clippy/clippy_lints/src/if_then_some_else_none.rs

## Purpose

`if_then_some_else_none.rs` suggests replacing `if cond { Some(value) } else { None }` with `cond.then(...)` or `cond.then_some(...)`.

## Important APIs/Data Structures

The pass is `IfThenSomeElseNone` with an MSRV field. It uses `higher::If`, `as_some_expr`, `is_none_expr`, eager/lazy evaluation selection, `Sugg`, and span-context helpers to build replacements.

## Control Flow

`check_expr` looks for non-expanded if/else expressions whose then block ends in `Some(arg)` and whose else branch is `None`. It rejects else-if clauses, const contexts, returns/yields inside the then block, old MSRVs, and cases requiring coercion. It chooses `then_some` when eager evaluation is suitable and available, otherwise `then` with a closure, preserving surrounding then-block statements when present.

## Dependencies

Dependencies include Clippy config/MSRV, eager-or-lazy analysis, expression visitors, const-context checks, HIR expression utilities, snippet helpers, and rustc diagnostics.

## Integration Points

The lint integrates as a standalone restriction lint and respects MSRV gates for `bool::then` and `bool::then_some`.

## Risks

Suggestion risk comes from evaluation order and coercions, so the lint uses eager/lazy analysis and skips adjustment-requiring cases. Blocks with statements require careful span reconstruction to preserve code inside the closure.

## Test/Build Signals

Tests should cover simple `Some`/`None`, statement-containing then blocks, eager `then_some`, lazy `then`, const contexts, MSRV gates, coercion cases, returns/yields, else-if exclusion, and macro expansions.
