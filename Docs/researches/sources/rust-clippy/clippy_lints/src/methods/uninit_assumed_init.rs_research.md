# Research: sources/rust-clippy/clippy_lints/src/methods/uninit_assumed_init.rs

## Purpose
Detects `MaybeUninit::uninit().assume_init()` patterns that immediately create uninitialized values.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`, receiving the call expression and receiver.

## Control Flow
The check identifies receivers that are calls to `MaybeUninit::uninit` and emits a lint on the `assume_init` call because the result is uninitialized and unsafe.

## Dependencies
Uses HIR method/call inspection, diagnostic item matching, type information, and `span_lint`.

## Integration Points
Emits `UNINIT_ASSUMED_INIT`, triggered from method-call analysis for `assume_init`.

## Risks
Unsafe code sometimes intentionally creates uninitialized memory, but this exact pattern is broadly dangerous and likely a bug.

## Test/Build Signals
Tests should cover direct `uninit().assume_init()`, initialized `MaybeUninit`, macro contexts, and non-`MaybeUninit` methods named `assume_init`.
