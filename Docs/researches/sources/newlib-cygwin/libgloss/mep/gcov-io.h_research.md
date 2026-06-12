# Research: sources/newlib-cygwin/libgloss/mep/gcov-io.h

## Purpose
Provides compact gcov integer serialization helpers for MeP profiling/coverage support.

## Important APIs/Data Structures
Defines guard `GCC_GCOV_IO_H` and static helpers `__store_long`, `__fetch_long`, `__write_long`, and `__read_long`.

## Control Flow
Stores and fetches multi-byte long values in byte arrays and wraps file I/O helpers around those conversions.

## Dependencies
Depends on `FILE`, `size_t`, and C library file I/O when read/write helpers are used.

## Integration Points
Used by MeP coverage/profiling runtime code that emits gcov-compatible binary data.

## Risks
Endianness and byte-count assumptions must match gcov format expectations. Static functions in a header duplicate code into each including translation unit.

## Test/Build Signals
Coverage output should be readable by gcov tools; compile failures indicate missing stdio/type includes at include sites.
