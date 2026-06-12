# Research: sources/newlib-cygwin/libgloss/visium/io-gdb.c

## Purpose

This file converts between newlib/POSIX data representations and GDB remote file-I/O protocol representations for Visium hosted I/O.

## Important APIs/Data Structures

- Conversion APIs: `__hosted_to_gdb_mode_t`, `__hosted_to_gdb_open_flags`, `__hosted_to_gdb_lseek_flags`, `__hosted_from_gdb_stat`, `__hosted_from_gdb_timeval`, and `__hosted_from_gdb_errno`.
- Uses `struct gdb_stat`, `struct gdb_timeval`, and `GDB_*` constants from `io.h`.

## Control Flow

Outbound conversions map individual mode/open/seek bits to GDB protocol constants. Inbound conversions copy stat/time fields into native structures and translate known remote errno values to local errno constants, defaulting unknown errors to `EIO`.

## Dependencies

It depends on `io.h`, `<fcntl.h>`, `<unistd.h>`, and `<errno.h>`.

## Integration Points

`syscalls.c` uses these helpers around every hosted `open`, `stat`, `fstat`, `gettimeofday`, `lseek`, and error path.

## Risks

`O_RDONLY` is zero on many systems, so the explicit `if (f & O_RDONLY)` branch contributes nothing; access mode handling relies on the remaining bits. Struct layout must match the GDB protocol.

## Test/Build Signals

Build signals are hosted Visium archives resolving all `__hosted_*` helpers. Runtime signals include accurate errno mapping and stat/time values from GDB file I/O.
