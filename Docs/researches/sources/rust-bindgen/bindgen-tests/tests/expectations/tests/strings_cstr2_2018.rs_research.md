# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/strings_cstr2_2018.rs

## Purpose

Rust 2018 CStr string constants: C strings use `std::ffi::CStr` with edition-compatible unsafe const construction. This report treats the checked-in Rust as the authoritative artifact for this work item.

## Important APIs/Data Structures

The public surface includes constants: `MY_STRING_UTF8`, `MY_STRING_INTERIOR_NULL`, `MY_STRING_NON_UTF8`.

## Control Flow

String constants are constructed at compile time from byte literals with explicit nul terminators; unchecked `CStr` construction relies on the generated literal being valid for the selected test case.

## Dependencies

`std::ffi::CStr` for borrowed nul-terminated strings.

## Integration Points

Connects bindgen string-constant options to Rust constant forms used by downstream FFI callers.

## Risks

Unsafe blocks and extern items assume the source ABI, object lifetime, and pointer validity are correct; the generated code does not enforce those contracts at runtime. String constants deliberately cover interior-nul and non-UTF-8 bytes, so callers must not assume Rust `str` semantics.

## Test/Build Signals

Top-level `allow` attributes suppress naming/dead-code warnings expected from generated FFI bindings.
