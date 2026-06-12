# Research: sources/newlib-cygwin/libgloss/nios2/io-fstat.c

## Purpose
This Nios II file implements ``fstat`` for the hosted QEMU/GDB semihosting library.

## Important APIs/Data Structures
Important symbols: `fstat`. Hosted operations/macros: `HOSTED_FSTAT`, `IO`.

## Control Flow
`fstat` passes the descriptor and a temporary `struct gdb_stat` to `HOSTED_FSTAT`, converts the GDB stat layout into Newlib `struct stat`, stores translated errno, and returns the host result.

## Dependencies
It includes `sys/types.h`, `sys/stat.h`, `unistd.h`, `errno.h`, `io.h` and, for I/O files, `io.h` for `gdb_parambuf_t`, `__io_hosted`, and conversion helpers.

## Integration Points
The Nios II make fragment builds this into `libnios2.a` with `-DHOSTED=1` for the QEMU-hosted linker script.

## Risks
When `HOSTED` is disabled, behavior is a local stub; when enabled, correctness depends on the host semihosting packet ABI and errno conversion.

## Test/Build Signals
No standalone unit test is present in this file. Build validation should confirm that Nios II `Makefile.inc` builds this into hosted `libnios2.a` with `HOSTED=1` where applicable, and runtime validation should exercise the exported symbol under the matching simulator/monitor.
