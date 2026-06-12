# Research: sources/newlib-cygwin/libgloss/m68k/io-gdb.c

## Purpose

Implements conversion helpers between newlib/POSIX types and GDB remote File-I/O protocol encodings.

## Important APIs and Data Structures

Exports `__hosted_to_gdb_mode_t`, `__hosted_to_gdb_open_flags`, `__hosted_to_gdb_lseek_flags`, `__hosted_from_gdb_stat`, `__hosted_from_gdb_timeval`, and `__hosted_from_gdb_errno`. Uses `struct gdb_stat`, `struct gdb_timeval`, and constants from `io.h`.

## Control Flow

Mode and flag helpers OR matching GDB bits from POSIX inputs. Stat/timeval helpers copy protocol fields into native structs. Errno conversion switches over GDB remote errno values and returns local errno constants, defaulting unknown values to `EIO`.

## Dependencies

Depends on `io.h`, `<fcntl.h>`, `<unistd.h>`, `<errno.h>`, and the big-endian layout assumption documented in `io.h`.

## Integration Points

All hosted `io-*.c` wrappers rely on these helpers to keep request packing and result conversion consistent.

## Risks

Any mismatch with the GDB RSP File-I/O encoding causes wrong flags, modes, timestamps, sizes, or errno values. The open flag test for `O_RDONLY` is limited by `O_RDONLY` commonly being zero.

## Test and Build Signals

Signals include hosted open/stat/lseek/gettimeofday tests returning correctly converted values and errno values matching host-side failures.
