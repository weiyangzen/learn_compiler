# Research: sources/rust/library/core/src/panic/location.rs

## Purpose

This file defines `core::panic::Location<'a>`, the panic/source-location metadata type returned by `Location::caller()` and exposed through panic info APIs. It records source file, line, and column and supports formatting, comparison, hashing, and C string access for interoperability.

The type is compiler-known through `#[lang = "panic_location"]` and is central to `#[track_caller]` behavior.

## Important APIs/Data Structures

- `pub struct Location<'a>` stores `filename: NonNull<str>`, `line: u32`, `col: u32`, and a lifetime marker `PhantomData<&'a str>`.
- `pub const fn caller() -> &'static Location<'static>` calls `crate::intrinsics::caller_location()` and is marked `#[track_caller]`.
- `pub const fn file(&self) -> &'a str` returns the source filename as a string.
- `pub const fn file_as_c_str(&self) -> &'a CStr` returns the filename as a nul-terminated C string.
- `pub const fn line(&self) -> u32` and `pub const fn column(&self) -> u32` expose numeric source coordinates.
- Trait impls include `PartialEq`, `Eq`, `Ord`, `PartialOrd`, `Hash`, `Debug`, `Display`, and unsafe `Send`/`Sync`.

## Control Flow

`Location::caller()` delegates entirely to the compiler intrinsic. Because it is `#[track_caller]`, the returned location follows caller propagation through tracked functions until reaching a non-tracked call body.

Comparison flow orders by file, then line, then column. Equality checks column and line before comparing the file string as a cheaper likely-difference path, while ordering uses the documented file-first priority.

`file_as_c_str` performs const raw-pointer work: it obtains the raw `str` pointer, computes the string byte length plus one using `size_of_val_raw(...).unchecked_add(1)`, constructs a raw byte slice, and then creates a `CStr` with `from_bytes_with_nul_unchecked`.

## Dependencies

The file depends on `crate::cmp::Ordering`, `crate::ffi::CStr`, `crate::fmt`, `crate::hash::{Hash, Hasher}`, `crate::marker::PhantomData`, and `crate::ptr::NonNull`. It also uses `crate::intrinsics::caller_location`, `crate::mem::size_of_val_raw`, and `crate::slice::from_raw_parts`.

Its safety relies on compiler construction of `Location` values: the filename pointer must be valid for the `str` length plus one trailing nul byte, and it must have no interior nul bytes for `file_as_c_str`.

## Integration Points

`Location` is consumed by `PanicInfo`, panic hooks, no-std panic handlers, `core::panicking`, and any API that wants source caller information. `std::panic::PanicHookInfo::location()` also points users toward this type.

`file_as_c_str` integrates Rust source locations with C/C++ APIs that expect `__FILE__`-style nul-terminated strings. `Display` integrates with panic output formatting by printing `file:line:column`.

## Risks

The raw filename representation is deliberately not a normal reference because it relies on an extra nul byte past the Rust string length. Any change to compiler-generated location storage must preserve this invariant.

The documentation warns that `file()` returns a compiler/source path string, not a target-platform `Path`. Cross-compilation and alternate module paths can produce surprising file values; code should not treat this as a normalized filesystem path.

`file_as_c_str` uses unchecked operations, so invalid compiler-provided metadata would become immediate unsafety. The `Send`/`Sync` impls also rely on immutable, static-like location data.

## Test/Build Signals

Doc examples exercise `Location::caller()` and `#[track_caller]` propagation. Good test signals include track-caller compiler tests, panic hook location tests, const caller-location tests, and tests for formatting/comparison behavior.

Build-sensitive attributes include `#[lang = "panic_location"]`, const-stability markers for caller and field access, and the `file_with_nul` stable API marker.
