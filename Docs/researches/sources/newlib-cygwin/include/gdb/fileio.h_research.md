# Research: sources/newlib-cygwin/include/gdb/fileio.h

## Purpose
Defines the host-independent File-I/O protocol constants and wire layouts used by GDB remote file operations. It avoids depending on host or target `fcntl`, `stat`, and errno values.

## Important APIs/Data Structures
Exports `FILEIO_O_*` open flags, supported flag masks, `FILEIO_S_*` mode bits, seek constants, protocol errno values, integer limits, fixed-width byte-array typedefs (`fio_int_t`, `fio_ulong_t`, etc.), `struct fio_stat`, and `struct fio_timeval`.

## Control Flow
There is no local flow. Remote file-I/O code serializes and deserializes fixed-size byte arrays, translates host values to these constants, and returns protocol errno values.

## Dependencies
None beyond the C compiler. The fixed-width types are arrays of `char`, deliberately avoiding host typedef assumptions.

## Integration Points
Used by GDB remote protocol file-I/O packets, remote stubs, simulators, and test harnesses that exchange file metadata.

## Risks
The protocol layouts are ABI. Host structs must be translated field by field; direct casting would be non-portable. Unsupported flags/modes must be rejected or masked consistently.

## Test/Build Signals
Signals include remote file-I/O packet tests, stat/timeval serialization tests, errno translation tests, and cross-endian/cross-word-size remote debugging scenarios.
