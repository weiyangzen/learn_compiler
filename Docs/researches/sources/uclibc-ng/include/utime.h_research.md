# Research: sources/uclibc-ng/include/utime.h

## Purpose
Declares the POSIX file timestamp update interface for `<utime.h>`.

## Important APIs/Data Structures
Defines `struct utimbuf` with `__time_t actime` and `__time_t modtime`. Declares `int utime(const char *file, const struct utimbuf *file_times)` and marks it with `libc_hidden_proto(utime)`.

## Control Flow
The header is guarded, includes feature/type definitions, optionally pulls `time_t` from `<time.h>` for X/Open modes, then exposes the structure and function prototype within `__BEGIN_DECLS`.

## Dependencies
Depends on `features.h`, `bits/types.h`, `and conditionally time.h. It relies on __time_t`, `__THROW`, `__nonnull`, and hidden-prototype macros.

## Integration Points
The declaration connects applications to the libc `utime` wrapper and gives internal libc code a hidden alias path.

## Risks
Time type width is controlled by lower-level type headers; ABI changes there affect `struct utimbuf`. The API accepts a nullable time buffer but a non-null file path, so annotations must stay in sync with implementation.

## Test/Build Signals
Compile tests should include `<utime.h>` under POSIX and X/Open feature modes. Runtime tests should verify explicit timestamp setting and NULL timestamp behavior against filesystem permissions and time width configuration.
