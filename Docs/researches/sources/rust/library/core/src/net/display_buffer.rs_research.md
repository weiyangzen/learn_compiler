# Research: sources/rust/library/core/src/net/display_buffer.rs

## Purpose

This file defines a small fixed-capacity formatting buffer used by `core::net` display implementations on slow paths when alignment formatting requires writing into a temporary buffer.

## Important APIs/Data Structures

- `DisplayBuffer<const SIZE: usize>` stores `buf: [MaybeUninit<u8>; SIZE]` and `len: usize`.
- `DisplayBuffer::new()` creates an empty buffer with all bytes uninitialized.
- `DisplayBuffer::as_str()` returns the initialized prefix as `&str`.
- The `fmt::Write` impl appends `&str` data with `write_str`.

## Control Flow

`write_str` converts the incoming string to bytes, checks whether the range `len..len + bytes.len()` fits in the fixed buffer via `get_mut`, copies the bytes into the uninitialized slice with `write_copy_of_slice`, advances `len`, and returns `Ok(())`; overflow returns `fmt::Error`. `as_str` assumes only the prefix up to `len` is initialized and UTF-8, then converts it with `str::from_utf8_unchecked`.

## Dependencies

The file depends on `mem::MaybeUninit`, `fmt`, and `str`. It relies on `MaybeUninit<[u8]>` slice helpers to initialize bytes without separately tracking each element.

## Integration Points

The type is `pub(super)`, so it is local to `core::net` parent modules. It plugs into generic formatting code through `fmt::Write`, letting IP/socket display logic format into a stack buffer before applying alignment/padding rules.

## Risks

The safety of `as_str` depends on all writes going through `write_str`, because that is what guarantees initialized UTF-8 bytes and a correct `len`. Any future method that mutates `buf` or `len` must maintain the same invariant. `self.len + bytes.len()` can theoretically overflow before `get_mut`; with small const buffers this is not practical, but the expression is still part of the bounds-check story. Overflow handling returns `fmt::Error`, so callers must not ignore failed formatting when the buffer is too small.

## Test/Build Signals

Signals include formatting tests in `core::net` display code, direct tests for exact-fit and overflow behavior if available, Miri tests for `MaybeUninit` initialization assumptions, and doctest/build coverage for `fmt::Write` integration. A normal `core` build verifies the private type compiles under const generics.
