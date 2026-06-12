# Research: sources/newlib-cygwin/libgloss/nios2/io-exit.c

## Purpose
This Nios II hosted `_exit` reports program termination to the host semihosting layer.

## Important APIs/Data Structures
Important symbols: `__attribute__`. Hosted operations/macros: `HOSTED_EXIT`.

## Control Flow
When `HOSTED` is enabled, `_exit` loops forever issuing `__io_hosted(HOSTED_EXIT, code)` so control does not return to application code.

## Dependencies
It depends on `io.h`, `HOSTED_EXIT`, and `__io_hosted`.

## Integration Points
The Nios II make fragment builds this into `libnios2.a` with `-DHOSTED=1` for the QEMU-hosted linker script.

## Risks
The infinite loop is intentional, but a host that ignores `HOSTED_EXIT` will repeatedly receive exit requests.

## Test/Build Signals
No standalone unit test is present in this file. Build validation should confirm that Nios II `Makefile.inc` builds this into hosted `libnios2.a` with `HOSTED=1` where applicable, and runtime validation should exercise the exported symbol under the matching simulator/monitor.
