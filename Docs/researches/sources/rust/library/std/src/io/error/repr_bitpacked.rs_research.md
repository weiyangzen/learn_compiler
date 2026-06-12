# Research: sources/rust/library/std/src/io/error/repr_bitpacked.rs

## Purpose

`repr_bitpacked.rs` implements the optimized internal representation for `io::Error` on 64-bit non-UEFI targets. Its goal is to store the logical `ErrorData` enum in one non-null pointer-sized word, reducing the size of `io::Error` and common `io::Result` instantiations.

The file is deliberately representation-only. It is selected by `error.rs` and is not part of the public API.

## Important APIs/Data Structures

- `Repr(NonNull<()>, PhantomData<ErrorData<Box<Custom>>>)` is the internal storage. `PhantomData` models ownership and drop semantics for `Custom`.
- Four tag values use the two least significant bits: `TAG_SIMPLE_MESSAGE` (`0b00`), `TAG_CUSTOM` (`0b01`), `TAG_OS` (`0b10`), and `TAG_SIMPLE` (`0b11`).
- `new_custom`, `new_os`, `new_simple`, and `new_simple_message` encode each logical variant.
- `data`, `data_mut`, and `into_data` decode into borrowed, mutable, or owned `ErrorData`.
- `decode_repr` is the unsafe shared decoder.
- `Drop for Repr` decodes the representation and reconstructs a `Box<Custom>` only for custom errors so heap storage is released.
- Static assertions validate pointer width, pointer/usize size equality, thin pointer size, alignment, tag values, and resulting `Repr`/`Result` sizes.

## Control Flow

Custom errors are boxed, converted to raw pointers, and tagged by adding `TAG_CUSTOM` with `wrapping_add`. Decoding subtracts the tag with `wrapping_byte_sub` and passes the raw custom pointer into the caller-supplied closure, allowing borrowed, mutable borrowed, or owned reconstruction.

OS errors and simple `ErrorKind` values are encoded as integer-like pointer values using `NonNull::without_provenance`; their payload is shifted into the high 32 bits while the low tag bits identify the variant. OS decoding sign-extends through an `i64` shift before returning `RawOsError`.

Simple static-message errors are stored as untagged pointers. This depends on `SimpleMessage` alignment leaving the bottom two bits zero and allows const construction without pointer tagging arithmetic.

`data()` and `data_mut()` decode without taking ownership. `into_data()` wraps `self` in `ManuallyDrop` before decoding, so `Box::from_raw` can transfer ownership without a second drop.

## Dependencies

The file depends on `super::{Custom, ErrorData, ErrorKind, RawOsError, SimpleMessage}` from `error.rs`, `core::ptr::NonNull`, `core::num::NonZeroUsize`, and `core::marker::PhantomData`.

It depends on `ErrorKind::from_prim` for decoding simple-kind payload bits and on `Custom`/`SimpleMessage` alignment set in `error.rs`.

## Integration Points

`error.rs` aliases this module's `Repr` on `all(target_pointer_width = "64", not(target_os = "uefi"))`. All public `io::Error` APIs are built on this representation through `new_*`, `data`, `data_mut`, and `into_data`.

The representation improves layout for `io::Result<()>` and `io::Result<usize>`, which matters to every I/O trait method returning `io::Result`.

## Risks

This file has the highest unsafe-code risk in the subset. Correctness depends on preserving pointer provenance for tagged custom pointers, never constructing null `NonNull` values, and only using untagged static-message pointers that are sufficiently aligned.

Only 32 bits are available for raw OS error payloads in this encoding. `error.rs` disables this representation on 64-bit UEFI because UEFI uses 64-bit error codes.

If `ErrorKind` discriminants or `from_prim` behavior change, the simple-kind encoding and decoding path must remain synchronized. Invalid kind bits currently reach `unreachable_unchecked` after a debug assertion.

Any changes to `Custom` or `SimpleMessage` alignment, pointer width assumptions, or target cfg selection can invalidate safety assumptions. The static assertions catch many but not all semantic mistakes.

## Test/Build Signals

The static assertions at the bottom of the file are primary build-time signals. They check pointer size, alignment, tag consistency, nonzero integer tags, and the intended sizes of `Repr`, `Option<Repr>`, and representative `Result` shapes.

Runtime test coverage comes through `error/tests.rs`, especially `test_os_packing`, `test_errorkind_packing`, `test_simple_message_packing`, and `test_custom_error_packing`. Debug assertions in constructors smoke-check that each encoding decodes to the expected variant during test or `-Zbuild-std` runs.
