# Research: sources/ninja/src/win32port.h

## Purpose
This header supplies integer typedefs and printf format macros for older Windows toolchains that may lack complete C99 integer support.

## Important APIs/data structures
It defines `int16_t`, `uint16_t`, `int64_t`, and `uint64_t` using built-in Windows-compatible types. It also defines `PRId64`, `PRIu64`, and `PRIx64` when missing. For MinGW it enables `__STDC_FORMAT_MACROS` and includes `inttypes.h`.

## Control flow
There is no runtime control flow. The header is a compile-time portability layer.

## Dependencies
It conditionally depends on MinGW's `inttypes.h`; otherwise it is self-contained.

## Integration points
Windows-facing headers such as `timestamp.h` and `util.h` include this file to get consistent fixed-width integer names and formatting support.

## Risks
Defining standard typedef names manually can conflict if included after another header that already defines them differently. The printf format macros assume Microsoft-style `I64` format specifiers.

## Test/build signals
Successful Windows/MSVC and MinGW builds are the main signal. Code using `TimeStamp` and `uint64_t` format macros indirectly validates it.
