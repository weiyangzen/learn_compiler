# Research: sources/rust-clippy/clippy_lints/src/loops/manual_while_let_some.rs

## Purpose
This submodule implements `MANUAL_WHILE_LET_SOME`, detecting `while !vec.is_empty()` loops that immediately pop and unwrap an element from the same vector.

## Important APIs/data structures
The entry point is `check(cx, full_cond, body, loop_span)`. `PopStmt` distinguishes whether the `pop().unwrap()` result is assigned to a local statement or appears anonymously as a call argument. `match_method_call` verifies diagnostic method identities.

## Control flow
The checker requires a negated `Vec::is_empty` condition and a block body with at least one statement. It examines only the first statement. `check_local` handles `let pat = vec.pop().unwrap();`, while `check_call_arguments` handles direct use of the pop expression as a function or method argument. `is_vec_pop_unwrap` accepts both `unwrap` and `expect`, verifies the receiver is `Vec::pop`, and uses spanless equality to ensure it is the same vector tested in the condition. The diagnostic rewrites the loop header to `while let Some(pat) = vec.pop()` and removes or replaces the pop expression.

## Dependencies
The file uses diagnostic items for `vec_is_empty`, `vec_pop`, `option_unwrap`, and `option_expect`, `SpanlessEq`, snippets, HIR statement matching, and multipart suggestions.

## Integration points
`loops/mod.rs` calls this for while loops after extracting the condition and body. It complements the more general `while_let_loop` lint by targeting a Vec-specific idiom.

## Risks
Only the first body statement is inspected. Anonymous replacements use the placeholder `element`, which could conflict with an existing binding. The same-vector check is expression-based and may miss aliases.

## Test/build signals
Tests should cover local assignment, function/method arguments, `unwrap` and `expect`, different vector receivers, non-Vec methods with same names, empty body, existing variable-name conflicts, and suggestion spans.
