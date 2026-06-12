# Research: sources/rust/library/std/src/ffi/mod.rs

## Purpose

This file is the public `std::ffi` module. It documents Rust-to-foreign string representations and re-exports C ABI scalar types, C string types, and OS string types.

## Important APIs/Data Structures

- Public child modules: `c_str` and `os_str`.
- C ABI type re-exports from `core::ffi`: `c_void`, integer/float C aliases such as `c_char`, `c_int`, `c_long`, `c_double`, variadic types `VaArgSafe` and `VaList`, and unstable size-related aliases `c_ptrdiff_t`, `c_size_t`, and `c_ssize_t`.
- C string re-exports: `CStr`, `CString`, `NulError`, `FromBytesUntilNulError`, `FromBytesWithNulError`, `FromVecWithNulError`, and `IntoStringError`.
- OS string re-exports: `OsStr` and `OsString`.

## Control Flow

There is no runtime control flow. The file is documentation plus module declarations and re-exports. Compile-time flow exposes `c_str`, imports C ABI aliases from `core`, imports C string items from `self::c_str`, imports OS string items from `self::os_str`, and declares `os_str`.

## Dependencies

The module depends on `core::ffi` for C ABI types, the local `c_str` module for C string APIs, and the local `os_str` module for OS string APIs. Documentation links refer to platform extension traits in `std::os::*::ffi` and to `std::env`.

## Integration Points

`std::ffi` is the main integration point for FFI string and ABI type users. It connects Rust `String`/`str` concepts to C-style nul-terminated strings through `CString`/`CStr`, and to platform-native strings through `OsString`/`OsStr`. It also exposes ABI aliases used in `extern` declarations and links to Unix and Windows extension traits.

## Risks

- Documentation must clearly distinguish Rust UTF-8 strings, C strings with nul terminators, and platform strings with non-UTF-8 representations.
- C variadic and size-related aliases are unstable and feature-gated.
- Re-export stability and paths are public API; changing them can break FFI code.
- Misuse of `CString`/`CStr` around interior nul bytes, encoding assumptions, or raw pointers is a caller-side safety risk documented by this module.

## Test/Build Signals

There are no local unit tests. Build signals are successful module resolution, re-export validity, and stability feature gates. Doctests in the module documentation exercise documented imports and links, while behavioral coverage belongs to the underlying `c_str` and `os_str` implementations.
