# Research: sources/rust/library/std/src/sys/io/error/windows/tests.rs

## Purpose
Tests Windows NTSTATUS error message formatting through the public `io::Error` display path.

## Important APIs/Data Structures
Defines `ntstatus_error`, using `STATUS_UNSUCCESSFUL | FACILITY_NT_BIT` and `Error::from_raw_os_error`.

## Control Flow
The test builds a raw OS error, formats it to a string, and asserts the formatting path did not fall back to a `FormatMessageW` failure message.

## Dependencies
Depends on Windows PAL constants and `crate::io::Error`.

## Integration Points
Protects the NTSTATUS branch in `windows.rs::error_string`, which is used when Windows APIs surface NTSTATUS encoded as HRESULT-like values.

## Risks
Risk is that it checks absence of a failure substring rather than exact text, so it detects gross failures but not message-quality regressions.

## Test/Build Signals
Signal is Windows std test execution; it is cfg-included only under the Windows error module's tests.
