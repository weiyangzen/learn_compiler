# Research: sources/rust/library/std/src/ffi/c_str.rs

## Purpose

This file is the `std::ffi::c_str` submodule. It provides the standard-library public path for C string types and C string conversion errors by re-exporting implementations from `alloc` and `core`.

## Important APIs/Data Structures

- Re-exports owned C string items from `alloc::ffi::c_str`: `CString`, `NulError`, `FromVecWithNulError`, and `IntoStringError`.
- Re-exports borrowed/core C string items from `core::ffi::c_str`: `CStr`, `FromBytesUntilNulError`, and `FromBytesWithNulError`.

There are no local structs, enums, functions, or impl blocks.

## Control Flow

There is no runtime control flow. The file only establishes public re-export bindings with stability attributes.

## Dependencies

The module depends on `alloc::ffi::c_str` for owned/allocation-backed C string functionality and `core::ffi::c_str` for borrowed C string functionality and byte-slice conversion errors.

## Integration Points

`ffi/mod.rs` declares this file as `pub mod c_str` and also re-exports these items at `std::ffi` top level. This gives users both `std::ffi::c_str::CString` and `std::ffi::CString` style access, subject to the item-level stability attributes.

## Risks

Because this is a re-export-only module, the main risk is public API drift: removing or changing a re-export would break stable paths. Correct behavior depends on the underlying `alloc` and `core` implementations, especially nul-byte validation and UTF-8 conversion behavior.

## Test/Build Signals

There are no local tests. Build success confirms all re-exported symbols exist and the declared stability attributes are valid. Behavioral tests live with the underlying C string implementations rather than this forwarding module.
