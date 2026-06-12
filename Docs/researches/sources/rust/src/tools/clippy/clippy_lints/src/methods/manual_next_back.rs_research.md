# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/manual_next_back.rs

## Purpose
Detects `.rev().next()` on double-ended iterators and suggests `.next_back()`.

## Important APIs/Data Structures
The entry point is `check(cx, expr, rev_call, rev_recv)`. It queries the receiver type and verifies implementation of the `DoubleEndedIterator` diagnostic trait.

## Control Flow
The function checks that the original receiver implements `DoubleEndedIterator`, the `rev` call resolves to `Iterator`, and the final `next` call also resolves to `Iterator`. If so, it emits `MANUAL_NEXT_BACK` and replaces the suffix after the original receiver with `.next_back()`.

## Dependencies
Uses Clippy diagnostics, trait implementation checks, type-based method resolution, HIR expressions, and diagnostic symbols.

## Integration Points
Called by method-chain analysis for `next` following `rev`. The lint declaration is in the parent methods module.

## Risks
The semantic replacement is valid only for double-ended iterators. The type and trait gates prevent applying it to custom unrelated methods named `rev` or `next`.

## Test/Build Signals
Tests should cover standard double-ended iterators, non-double-ended iterators, custom method names, and exact replacement spans.
