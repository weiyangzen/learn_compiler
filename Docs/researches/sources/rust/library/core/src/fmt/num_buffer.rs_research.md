# Research: sources/rust/library/core/src/fmt/num_buffer.rs

## Purpose

`num_buffer.rs` defines the unstable caller-owned buffer type used by integer `format_into` methods. It gives integer types a compile-time maximum decimal digit capacity and wraps a lazily initialized byte array.

## Important APIs and Data Structures

- `NumBufferTrait` exposes `const BUF_SIZE` for each primitive integer type.
- `impl_NumBufferTrait!` implements the trait for signed and unsigned integer pairs.
- `NumBuffer<T>` stores `[MaybeUninit<u8>; 40]` plus `PhantomData<T>`.
- `NumBuffer::new()` creates an uninitialized reusable buffer.
- `NumBuffer::capacity()` reports the internal array length.

## Control Flow

The trait implementations compute decimal capacities from each type's maximum value, adding room for a minus sign for signed types. `NumBuffer::new` initializes only the wrapper; the actual bytes remain `MaybeUninit` until `format_into` writes a suffix. Formatting code in `num.rs` uses `capacity` and the internal buffer to right-align generated decimal bytes.

## Dependencies

The file depends on `crate::mem::MaybeUninit`, `core::marker::PhantomData`, and the integer `ilog(10)` constants. It is tied to the unstable `int_format_into` feature.

## Integration Points

`NumBuffer` is imported by `fmt::num` and used by primitive integer inherent `format_into` methods. It is public through `core::fmt::NumBuffer` when the unstable feature is enabled.

## Risks

The array is currently hard-coded to 40 bytes instead of using `T::BUF_SIZE`, so any future type expansion or const-generic refactor must preserve the maximum decimal width plus sign. Consumers must only read initialized suffixes; exposing `buf` beyond the crate would be unsound.

## Test and Build Signals

Signals include successful builds with `#![feature(int_format_into)]`, rustdoc examples for signed and unsigned values, and formatting tests for zero, negative values, and max-width integers including `i128::MIN` and `u128::MAX`.
