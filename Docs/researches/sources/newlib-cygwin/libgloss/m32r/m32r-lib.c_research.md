# Research: sources/newlib-cygwin/libgloss/m32r/m32r-lib.c

## Purpose
M32R low-level UART/debug helper library and trap-vector installation helpers. M32R libgloss support for simulator, Mon2000, UART/debug output, trap syscalls, and an embedded GDB remote stub.

## Important APIs/Data Structures
Primary functions/entry labels: `rx_rdy`, `tx_rdy`, `rx_uchar`, `tx_char`, `getDebugChar`, `putDebugChar`, `exceptionHandler`, `getExceptionHandler`. Local macros/constants: `UART_INCHAR_ADDR`, `UART_OUTCHR_ADDR`, `UART_STATUS_ADDR`, `UART_INPUT_EMPTY`, `UART_OUTPUT_EMPTY`, `TRAP_VECTOR_BASE_ADDR`.

## Control Flow
Control flow follows the local target-support role: setup functions initialize state or metadata, service functions translate newlib calls into target monitor operations, and helper routines return simple status values to the caller.

## Dependencies
Uses `syscall.h`, `eit.h`, trap assembly, Mon2000 trap #15 conventions, UART-mapped addresses, and GDB remote protocol helpers.

## Integration Points
Built by `m32r/Makefile.inc` into `crt0.o`, `libgloss.a`, `libmon.a`, monitor specs/scripts, and standalone debug objects.

## Risks
Syscall numbers, register conventions, and trap return/errno conventions must match the simulator or monitor exactly.

## Test/Build Signals
The M32R build should produce `libgloss.a`, `libmon.a`, `m32r-lib.o`, and `m32r-stub.o`; monitor/GDB sessions are key runtime signals.
