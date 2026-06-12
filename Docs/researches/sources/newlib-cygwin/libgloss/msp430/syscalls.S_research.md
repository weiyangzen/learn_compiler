# Research: sources/newlib-cygwin/libgloss/msp430/syscalls.S

## Purpose
This MSP430 simulator syscall table defines weak function symbols at reset-vector-like addresses derived from `SYS_*` numbers.

## Important APIs/Data Structures
Important symbols: `\name`, `isatty`, `_isatty`, `getpid`, `gettimeofday`. Macros/constants: `SC`. Weak symbols: `\name`, `isatty`, `_isatty`, `getpid`, `gettimeofday`.

## Control Flow
The assembler macro assigns each syscall symbol to `0x180 + SYS_number`, allowing the simulator to intercept a CALL into the low address range; local `isatty`, `_isatty`, `getpid`, and `gettimeofday` return simple constants.

## Dependencies
It depends on `../syscall.h`, `memmodel.h`, and the simulator convention that catches calls into the `0x0000` to `0x01ff` range.

## Integration Points
It supplies simulator-only syscall entry points for the MSP430 libgloss library.

## Risks
The ABI relies on function addresses, so changing syscall numbers or linker placement can silently redirect calls.

## Test/Build Signals
No standalone unit test is present in this file. Build validation should confirm that MSP430 `Makefile.inc`/CRT ordering should assemble this with the selected memory model, and runtime validation should exercise the exported symbol under the matching simulator/monitor.
