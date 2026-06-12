# Research: sources/rust-clippy/clippy_lints/src/loops/single_element_loop.rs

## Purpose
This file implements `SINGLE_ELEMENT_LOOP`, warning when a for loop iterates over a one-element array or one-element array iterator and can be replaced by a direct binding.

## Important APIs/data structures
The entry point is `check(cx, pat, arg, body, expr)`. It recognizes one-element arrays through borrowed array expressions, `.iter()`, `.iter_mut()`, `.into_iter()`, and direct array iteration in Rust 2021 or later.

## Control flow
The checker extracts the sole array element and the prefix needed for the replacement (`&`, `&mut`, or empty). It requires a non-empty block body and rejects bodies containing break or continue. It builds snippets for the pattern, element expression, and block contents, wrapping or-patterns and low-precedence reference expressions as needed. If the sole element is itself a range literal, it emits a special diagnostic suggesting the user may have meant to iterate over the range rather than over an array containing the range.

## Dependencies
The module depends on HIR expression and pattern matching, source indentation and snippets, break/continue visitors, edition checks, expression precedence, and range literal detection.

## Integration points
`loops/mod.rs` calls this for every for loop before `same_item_push` and other body idiom checks. It emits a full block replacement for the loop when applicable.

## Risks
Direct array iteration is edition-sensitive, so the checker gates it to Rust 2021 or later. Suggestions can be invalid if snippets are unavailable or comments/formatting are unusual, but applicability is adjusted through snippet helpers.

## Test/build signals
Tests should cover borrowed arrays, mutable borrowed arrays, `.iter`, `.iter_mut`, `.into_iter`, direct arrays by edition, or-patterns, low-precedence expressions, range elements, break/continue suppression, and empty bodies.
