# Research: sources/newlib-cygwin/libgloss/visium/io.h

## Purpose

`io.h` defines the Visium hosted-I/O ABI shared by syscall implementations and GDB conversion helpers.

## Important APIs/Data Structures

- `HOSTED_*` constants enumerate board-hosted operations.
- Declares board hook `__io_hosted(int func, void *args)`.
- Defines `gdb_mode_t`, `gdb_time_t`, `struct gdb_stat`, `struct gdb_timeval`, and `gdb_parambuf_t`.
- Defines GDB open flags, mode bits, errno values, and seek constants.
- Declares all `__hosted_*` conversion helpers.

## Control Flow

The header has no runtime flow. It establishes layout and numeric contracts for callers and providers of hosted I/O.

## Dependencies

It depends on `<stdint.h>`, `<sys/types.h>`, `<sys/time.h>`, and `<sys/stat.h>`.

## Integration Points

`io-gdb.c` implements its conversion declarations, and `syscalls.c` relies on the types and constants while talking to GDB or simulator file I/O.

## Risks

Protocol structs use fixed-width fields and assume the target representation matches the remote file-I/O expectations. Any layout or endian mismatch corrupts file metadata.

## Test/Build Signals

Build signals are successful inclusion from both hosted syscall backends. Runtime validation is indirect through correct open/stat/time/error behavior.
