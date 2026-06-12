# Research: sources/rust-clippy/clippy_lints/src/methods/clone_on_copy.rs

## Purpose
Detects `.clone()` calls on values whose resulting type implements `Copy` and suggests removing the clone or dereferencing the receiver.

## Important APIs/Data Structures
The entry point is `check`. It uses receiver adjustments, `Adjust::Deref`, parent HIR node inspection, `MatchSource`, and `is_copy` to determine whether the clone is redundant and how to rewrite it.

## Control Flow
The check first confirms the called method belongs to the `Clone` trait. It computes adjusted receiver and result types, skips double-reference cases and contexts where clone affects borrowing, then checks whether the clone result is `Copy`. It builds either the original receiver snippet or a dereferenced receiver snippet depending on autoderef count and parent expression syntax.

## Dependencies
Uses `clippy_utils` diagnostics, snippets, `is_copy`, and rustc type adjustment/parent-node APIs. It also uses forced trimmed paths for readable type names.

## Integration Points
Called by the methods lint dispatcher for `clone` method calls under `CLONE_ON_COPY`.

## Risks
Removing clone can change borrow behavior in suffix expressions, address-of contexts, `?` desugaring, and by-ref let bindings, all of which are explicitly considered. Remaining risk is around subtle autoderef/autoref changes.

## Test/Build Signals
Tests should cover plain `Copy` values, references, method-call receivers, field/index/try contexts, by-ref bindings, double references, non-`Copy` clones, and type-name diagnostics.
