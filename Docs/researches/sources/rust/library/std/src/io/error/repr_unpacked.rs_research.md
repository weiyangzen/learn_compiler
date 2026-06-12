# Research: sources/rust/library/std/src/io/error/repr_unpacked.rs

## Purpose

`repr_unpacked.rs` provides the simple internal representation for `io::Error` on targets where the 64-bit bitpacked layout is unavailable or unsuitable. It is selected for non-64-bit targets and for UEFI.

The file prioritizes directness over compact layout: `Repr` is just a wrapper around the logical `ErrorData<Box<Custom>>` enum.

## Important APIs/Data Structures

- `type Inner = ErrorData<Box<Custom>>` names the owned representation.
- `pub(super) struct Repr(Inner)` stores one logical error variant.
- Constructors mirror the bitpacked API: `new_custom`, `new_os`, `new_simple`, and `new_simple_message`.
- Accessors mirror the bitpacked API: `into_data`, `data`, and `data_mut`.

## Control Flow

Construction simply wraps the corresponding `ErrorData` variant. There is no pointer tagging, manual decoding, or custom drop implementation.

`data()` matches on `&self.0` and returns copied scalar variants, the static message pointer, or a borrowed `&Custom`. `data_mut()` similarly returns a mutable `&mut Custom` for the custom case and copied/scalar information for other cases. `into_data()` consumes `Repr` and returns the owned enum.

## Dependencies

The file depends only on `super::{Custom, ErrorData, ErrorKind, RawOsError, SimpleMessage}` from `error.rs`. It has no direct dependency on `sys::io`, allocator APIs beyond the boxed custom payload type, or platform-specific code.

## Integration Points

`error.rs` aliases this module's `Repr` under `cfg(any(not(target_pointer_width = "64"), target_os = "uefi"))`. The API surface is intentionally identical to `repr_bitpacked.rs`, allowing `Error` methods to be representation-agnostic.

This module is the correctness fallback for targets where raw error codes are not guaranteed to fit the bitpacked representation or where pointer width makes packing ineffective.

## Risks

The main risk is behavioral drift from `repr_bitpacked.rs`. Since `error.rs` relies on both modules exposing the same semantics, any future variant or accessor change must be made in both representations.

This representation is larger than the optimized one, so target cfg mistakes can regress memory layout and `io::Result` size. That is a performance/layout risk rather than a semantic one.

## Test/Build Signals

The shared tests in `error/tests.rs` validate public behavior independent of representation. The suite covers size, debug output, raw OS errors, simple kinds, static messages, custom errors, and downcasting.

Unlike `repr_bitpacked.rs`, this file has no representation-specific static assertions because it relies on Rust's ordinary enum and box layout.
