# Research: sources/nasm/include/nasmint.h

## Purpose
`nasmint.h` is NASM's fallback subset of `<inttypes.h>` for platforms without standard fixed-width integer definitions and format macros.

## Important APIs/Data Structures
- Defines `int8_t`/`uint8_t`, `int16_t`/`uint16_t`, `int32_t`/`uint32_t`, and `int64_t`/`uint64_t` from native C integer limits.
- Defines `INT*_C`, `UINT*_C`, `INT*_MIN/MAX`, `UINT*_MAX`.
- Defines `PRI*` and `SCN*` format modifier macros for fixed-width integer printing/scanning.

## Control Flow
Compile-time preprocessor checks select the native type whose limit matches the required width or emit an error if no suitable type exists.

## Dependencies
It includes `<limits.h>` only.

## Integration Points
`compiler.h` includes this file when `<inttypes.h>` is unavailable, making it foundational for all fixed-width integer use in NASM.

## Risks
The header assumes the preprocessor can reliably compare relevant limits and notes that oversized numbers may be truncated by some preprocessors. Non-two's-complement or unusual integer models may fail or behave unexpectedly.

## Test/Build Signals
Configured builds without `<inttypes.h>` are required to exercise this file. Compile-time checks and format-string tests for all widths validate the fallback.
