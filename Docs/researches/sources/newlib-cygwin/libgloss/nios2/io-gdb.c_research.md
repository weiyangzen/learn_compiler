# Research: sources/newlib-cygwin/libgloss/nios2/io-gdb.c

## Purpose
Implements the Nios II conversion layer between newlib/libgloss POSIX-like calls and GDB remote File-I/O protocol encodings.

## Important APIs/Data Structures
Exports `__hosted_to_gdb_mode_t`, `__hosted_to_gdb_open_flags`, `__hosted_to_gdb_lseek_flags`, `__hosted_from_gdb_stat`, `__hosted_from_gdb_timeval`, and `__hosted_from_gdb_errno`. Uses `struct gdb_stat`, `struct gdb_timeval`, GDB flag constants, and endian-aware `SWAP32`/`SWAP64` macros from `io.h`.

## Control Flow
The outbound helpers OR together only the supported mode/open/seek bits. Inbound helpers copy GDB protocol structures into native `struct stat`/`struct timeval`, byte-swapping on little-endian targets. Errno conversion switches known GDB errno numbers to local errno values and maps unknown values to `EIO`.

## Dependencies
Depends on `io.h`, `<fcntl.h>`, `<unistd.h>`, and `<errno.h>`. The file is shared by the individual Nios II syscall wrappers and assumes the protocol structures declared in `io.h` match GDB's big-endian remote File-I/O layout.

## Integration Points
Integrated by `io-open.c`, `io-lseek.c`, `io-stat.c`, `io-gettimeofday.c`, and other hosted wrappers through conversion prototypes in `io.h`.

## Risks
The `O_RDONLY` conversion is effectively zero-valued, so tests must not expect a set bit for read-only. Protocol layout, native `struct stat` field widths, and endian handling are sensitive ABI points.

## Test/Build Signals
Compile with both endian variants if available, and run semihosting file operations that cover open flags, seek flags, stat/time conversion, and unknown errno fallback.
