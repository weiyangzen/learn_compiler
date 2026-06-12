# Research: sources/newlib-cygwin/libgloss/nios2/io.h

## Purpose
Defines the shared Nios II hosted/unhosted I/O contract and the GDB File-I/O protocol data layout used by the wrapper sources.

## Important APIs/Data Structures
Defines `HOSTED_*` request codes, `gdb_parambuf_t`, `struct gdb_stat`, `struct gdb_timeval`, GDB open/mode/errno/seek constants, `__io_hosted`, and conversion helper prototypes. In non-hosted builds, `IO`-tagged users emit `.gnu.warning` strings.

## Control Flow
There is no runtime control flow in hosted mode beyond declarations and constants. In non-hosted mode, including files set `IO` before inclusion so this header emits a linker warning object naming the unsupported I/O function.

## Dependencies
Depends on `HOSTED` and `IO` preprocessor symbols plus standard newlib types from `<stdint.h>`, `<sys/types.h>`, `<sys/time.h>`, and `<sys/stat.h>` when hosted.

## Integration Points
It is the common contract between all `libgloss/nios2/io-*.c` wrappers, `io-gdb.c`, `io-nios2.S`, and the semihosting protocol document.

## Risks
The four-word parameter buffer and 32-bit pointer casts assume the Nios II ABI expected by the semihosting agent. Any mismatch with GDB File-I/O structure packing or byte order will corrupt results.

## Test/Build Signals
Preprocessor-only validation should compile representative hosted and unhosted wrappers. Link tests should confirm `.gnu.warning` emission for unhosted I/O users.
