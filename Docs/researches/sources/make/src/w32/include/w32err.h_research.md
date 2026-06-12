# Research: sources/make/src/w32/include/w32err.h

## Purpose

`w32/include/w32err.h` declares Windows error-to-string mapping support for GNU Make.

## Important APIs and Data Structures

- `map_windows32_error_to_string(DWORD error)` returns a textual description for a Windows error code.
- `EXTERN_DECL` is defined if needed so the header can be included in contexts that customize declaration style.

## Control Flow

There is no runtime control flow in this header. It provides a single error-formatting declaration for Windows-specific code.

## Dependencies

The declaration uses Win32 `DWORD`, so including code must have Windows type definitions available through its include chain. The implementation is outside this listed subset, in the Windows subprocess/error support code.

## Integration Points

Windows process and compatibility code can use this function to present Win32 failures in GNU Make diagnostics.

## Risks

The header assumes `DWORD` is already known; missing Windows includes can cause compile failures. Error formatting behavior depends entirely on the implementation, so callers should treat the returned string's ownership/lifetime according to that implementation.

## Test and Build Signals

Signals include Windows builds including this header from subprocess code, diagnostics for failed process creation or I/O, and tests that expected Win32 errors produce useful messages.
