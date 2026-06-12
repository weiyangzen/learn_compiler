# Research: sources/rust/src/tools/clippy/clippy_lints/src/casts/unnecessary_cast.rs

## Purpose
This file implements `UNNECESSARY_CAST`, identifying casts that can be removed or replaced by suffixed literals without changing meaning.

## Important APIs/data structures
The main `check` function returns whether it emitted a lint, allowing `casts/mod.rs` to short-circuit later checks. Helpers include literal handling, type-alias detection, `MaybeParenOrBlock`, inference-sensitive receiver-path walkers, and source-reconstruction utilities.

## Control flow
The checker first handles raw pointer casts to the same type and constness, excluding aliases, cfg-dependent types, and inferred pointers. It then rejects non-primitive target paths and casts sourced from type aliases. Numeric literal casts are rewritten to suffixed literals when safe. Same-type casts are removed unless external macro, alias, borrow-temporary, precedence, or inference-sensitive receiver-chain conditions make removal risky. Suggestions add parentheses or block braces when needed to preserve parsing and temporary semantics.

## Dependencies
It depends on rustc HIR expression, path, parent-node, literal, and generic-argument APIs; type adjustments; Clippy visitors, numeric literal parsing, type-alias checks, source snippets, and diagnostics.

## Integration points
`casts/mod.rs` calls this first for explicit casts and skips the rest of explicit-cast checking if it returns true, because removing an unnecessary cast is the most direct fix.

## Risks
This is a high-risk lint because removing a cast can affect type inference, method resolution, temporary lifetimes, macro hygiene, and alias readability. The extensive suppression logic exists to avoid those semantic changes.

## Test/build signals
Tests should cover numeric literals, same-type casts, raw pointers, type aliases, cfg-dependent aliases, macro contexts, borrow parents, method receiver inference chains, generic passthrough calls, precedence-sensitive expressions, and returned boolean short-circuit behavior.
