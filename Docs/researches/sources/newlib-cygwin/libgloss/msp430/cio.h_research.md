# Research: sources/newlib-cygwin/libgloss/msp430/cio.h

## Purpose
This MSP430 header defines the CIO host-I/O buffer layout and command opcodes used by C and assembly CIO support.

## Important APIs/Data Structures
Macros/constants: `CIO_BUF_SIZE`, `CIO_OPEN`, `CIO_CLOSE`, `CIO_READ`, `CIO_WRITE`, `CIO_LSEEK`, `CIO_UNLINK`, `CIO_GETENV`, `CIO_RENAME`, `CIO_GETTIME`, `CIO_GETCLK`, `CIO_SYNC`. Declared data/functions: `extern __CIOBUF__TYPE__ __CIOBUF__;`, `extern void _libgloss_cio_hook (void);`.

## Control Flow
Callers fill `__CIOBUF__.length`, `parms`, and `buf`, set a `CIO_*` command, and invoke `_libgloss_cio_hook` for debugger/simulator processing.

## Dependencies
It depends on the shared `__CIOBUF__` object and hook symbol defined in `cio.S`.

## Integration Points
`write.c` and `unlink.c` use this protocol to implement host-backed file operations.

## Risks
The fixed `CIO_BUF_SIZE` and byte-packed fields require careful chunking and endian-neutral parameter encoding.

## Test/Build Signals
No standalone unit test is present in this file. Build validation should confirm that MSP430 `Makefile.inc`/CRT ordering should assemble this with the selected memory model, and runtime validation should exercise the exported symbol under the matching simulator/monitor.
