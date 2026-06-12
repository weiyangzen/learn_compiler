# Research: sources/rust/library/core/src/num/imp/overflow_panic.rs

## Purpose

`overflow_panic.rs` centralizes cold panic functions for strict integer overflow operations. Sharing these functions avoids instantiating identical panic paths for every primitive method.

## Important APIs and Data Structures

- Panic functions: `add`, `sub`, `mul`, `div`, `rem`, `neg`, `shr`, `shl`, and `cast_integer`.
- Every function is `const fn`, `#[cold]`, and `#[track_caller]`.

## Control Flow

Each function immediately calls `panic!` with the operation-specific overflow message. There is no recovery path.

## Dependencies

The file depends only on Rust core panic machinery. Visibility is restricted to `crate::num`.

## Integration Points

Strict integer methods call these functions when checked arithmetic detects overflow or invalid shifts/casts. `#[track_caller]` preserves the public caller location in panic diagnostics.

## Risks

Changing message text can affect tests and diagnostics. Removing `const fn` would break const-evaluable strict operations. Removing `#[cold]` could hurt code layout for hot arithmetic paths.

## Test and Build Signals

Signals include strict arithmetic tests for every operation, const-context overflow diagnostics, panic location checks, and message checks for shift and integer-cast overflow paths.
