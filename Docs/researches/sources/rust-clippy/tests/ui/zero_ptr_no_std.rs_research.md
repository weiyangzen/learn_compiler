# Research: sources/rust-clippy/tests/ui/zero_ptr_no_std.rs

## Purpose
Ensures `zero_ptr` diagnostics work in `#![no_std]` library contexts.

## Important APIs/Data Structures
Primary lint: `clippy::zero_ptr`. Defines `main`-like exported function using raw pointer casts from zero.

## Control Flow
All direct zero-to-pointer casts in the function trigger diagnostics.

## Dependencies
Depends on `core` availability only; crate is `no_std` and `lib`.

## Integration Points
Protects suggestions that must not require `std` in no-std crates.

## Risks
A std-only suggestion would be invalid for embedded or no-std users.

## Test/Build Signals
`deny(clippy::zero_ptr)` requires all marked diagnostics in UI testing.
