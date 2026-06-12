# Research: sources/rust/library/std/tests/windows.rs

## Purpose
This Windows-only regression test checks that `OsString`/`PathBuf` preserve non-UTF-8 knowledge when a path extension contains an unpaired surrogate, preventing accidental successful UTF-8 conversion.

## Important APIs/Data Structures
- `OsString`, `PathBuf`, and `OsStringExt::from_wide` are used.
- The wide string includes `0xd800`, an unpaired surrogate that is not valid UTF-8.

## Control Flow
The test creates a UTF-8 path, replaces its extension with the non-UTF-8 `OsString`, converts the path back into an `OsString`, then calls `into_string().unwrap()`. The test is annotated `#[should_panic]`, so the unwrap must fail.

## Dependencies
The file is gated by `#![cfg(windows)]` and depends on `std::ffi::OsString`, `std::os::windows::ffi::OsStringExt`, and `std::path::PathBuf`.

## Integration Points
It integrates with Windows-specific WTF-16 path handling and `OsString` conversion behavior. It is tied to regression issue 126291.

## Risks
The test intentionally panics. A false pass would mean invalid UTF-16/UTF-8 metadata was lost and `into_string` unexpectedly succeeded.

## Test/Build Signals
The single `#[should_panic]` test passes only when the invalid extension causes UTF-8 conversion to fail.
