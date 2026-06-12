# Research: sources/ninja/src/timestamp.h

## Purpose
This header defines Ninja's cross-platform file timestamp type. It treats timestamps as comparable opaque integer values rather than wall-clock times.

## Important APIs/data structures
The only exported data structure is `typedef int64_t TimeStamp;`. On Windows the header includes `win32port.h`; on other platforms it ensures `__STDC_FORMAT_MACROS` and includes `inttypes.h`.

## Control flow
There is no runtime control flow. The header normalizes type availability for code that stores and compares modification times.

## Dependencies
Dependencies are minimal: `win32port.h` supplies integer typedefs for Windows compatibility, while POSIX-like builds use standard integer headers.

## Integration points
`TimeStamp` is used by disk interfaces, build logs, dependency scanning, and tests that compare mtimes. The type contract supports POSIX nanosecond-like values and Windows file-time-like values as signed 64-bit integers.

## Risks
Because timestamps are opaque, code must not assume epoch units or convert them to real dates without platform-specific knowledge. Sentinel values such as `0` for missing and negative values for errors are conventions in surrounding code, not encoded by the type itself.

## Test/build signals
Build success confirms integer type availability. Behavioral validation appears in disk and restat-related tests that compare timestamp ordering rather than absolute time.
