# Research: sources/rust/library/std/src/sys/pal/windows/api.rs

## Purpose
This file provides safer, centralized wrappers and helpers for selected Windows APIs, especially UTF-16 constants, `SetFileInformationByHandle`, last-error handling, and `UNICODE_STRING` construction.

## Important APIs and Data Structures
Macros `wide_str!`, `utf16!`, and `unicode_str!` create compile-time UTF-16 and Unicode string values. `utf16_len` and `to_utf16` perform const UTF-8 to UTF-16 conversion. `SetFileInformation` and `SizedSetFileInformation` associate Windows file information structs with their information classes. `set_file_information_by_handle`, `get_last_error`, `WinError`, and `UnicodeStrRef` are the main runtime helpers.

## Control Flow
The UTF-16 macros compute constant arrays and reject interior NULs for null-terminated strings. `set_file_information_by_handle` delegates to the raw Windows API and immediately maps zero return to `get_last_error`. `WinError` exposes selected known error constants. `UnicodeStrRef::new` builds a `UNICODE_STRING` view, using a static NUL buffer for empty strings and adjusting `Length` versus `MaximumLength` depending on null termination.

## Dependencies
The file depends on `core` only plus the local Windows C definitions module `super::c`, matching its stated goal of keeping wrappers low in the dependency stack.

## Integration Points
Higher-level Windows filesystem and OS code use these helpers to reduce repeated unsafe blocks and centralize Windows ABI safety assumptions.

## Risks
Const UTF-16 conversion assumes valid Rust `str` input and does not implement a general decoder. `SetFileInformation` safety relies on correct trait implementations matching Windows information classes. `UnicodeStrRef` is a borrowed view, so backing slices must outlive API calls.

## Test and Build Signals
`api/tests.rs` validates UTF-16 macro behavior with ASCII, BMP, non-BMP, and non-English strings. Windows target builds validate FFI type compatibility.
