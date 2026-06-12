# Research: sources/rust/src/tools/clippy/clippy_lints/src/loops/manual_flatten.rs

## Purpose
This file implements `MANUAL_FLATTEN`, warning on `for` loops over `Option` or `Result` items where the body only handles `Some` or `Ok` through an `if let`.

## Important APIs/Data Structures
The entry point is `check(cx, pat, arg, body, span, msrv)`. It uses `higher::IfLet`, HIR pattern matching on tuple-struct variants, MSRV `ITER_FLATTEN`, and snippet utilities for multipart suggestions.

## Control Flow
The check peels the loop body and matches `if let Some(inner_pat) = loop_pat` or `if let Ok(inner_pat) = loop_pat` with no `else`. It confirms the loop pattern is a simple binding, the bound value is not reused in the body, the inner pattern is irrefutable, spans are not macro expansions, and the configured MSRV supports `Iterator::flatten`. It then suggests adding `.flatten()` to the iterator, replacing the loop pattern with the inner pattern, and removing the `if let` wrapper.

## Dependencies
It uses `clippy_utils` HIR helpers, MSRV utilities, constructor/lang-item resolution, type inspection for reference-to-reference `.copied()`, comment detection, indentation, and snippet reindentation.

## Integration Points
Called by `Loops::check_for_loop`. It uses `make_iterator_snippet` from `loops/utils.rs` and the `MANUAL_FLATTEN` lint declared in `loops/mod.rs`.

## Risks
Suggestion correctness can be affected by comments, macro spans, nested references, and pattern refutability. The check is intentionally limited to single `if let` bodies with no `else`.

## Test/Build Signals
Important tests include `Option`, `Result`, reference items requiring `.copied()`, comments in the body, macro-expanded loops, reused outer bindings, refutable inner patterns, and MSRV below `Iterator::flatten`.
