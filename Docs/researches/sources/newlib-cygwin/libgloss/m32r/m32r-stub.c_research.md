# Research: sources/newlib-cygwin/libgloss/m32r/m32r-stub.c

## Purpose
M32R embedded GDB remote stub with register packet processing, memory access, branch stepping, exception handling, and GDB console output. M32R libgloss support for simulator, Mon2000, UART/debug output, trap syscalls, and an embedded GDB remote stub.

## Important APIs/Data Structures
Primary functions/entry labels: `handle_exception`, `crc32`, `hex`, `getpacket`, `putpacket`, `set_mem_err`, `mem_safe`, `get_char`, `set_char`, `mem2hex`, `hex2mem`, `bin2mem`, `computeSignal`, `hexToInt`, `isShortBranch`, `isLongBranch`, `isBranch`, `willBranch`, `branchDestination`, `branchSideEffects`. Local macros/constants: `BUFMAX`, `NUMREGS`, `NUMREGBYTES`, `STACKSIZE`, `BAD_RANGE_ONE_START`, `BAD_RANGE_ONE_END`, `BAD_RANGE_TWO_START`, `BAD_RANGE_TWO_END`, `INSTRUCTION_SIZE`, `TRAP1`, `NOOP`, `BREAKPOINT`. Includes: `syscall.h`.

## Control Flow
Exception handlers stash registers, `handle_exception` negotiates GDB remote packets, memory/register commands mutate target state, stepping plants temporary traps around branch destinations, and resume paths restore registers before returning to target code.

## Dependencies
Uses `syscall.h`, `eit.h`, trap assembly, Mon2000 trap #15 conventions, UART-mapped addresses, and GDB remote protocol helpers. Direct includes in this file are `syscall.h`.

## Integration Points
Built by `m32r/Makefile.inc` into `crt0.o`, `libgloss.a`, `libmon.a`, monitor specs/scripts, and standalone debug objects.

## Risks
Syscall numbers, register conventions, and trap return/errno conventions must match the simulator or monitor exactly. Debugger protocol and exception-vector code directly touches target memory/register state; packet parsing or vector mistakes can make debugging impossible.

## Test/Build Signals
The M32R build should produce `libgloss.a`, `libmon.a`, `m32r-lib.o`, and `m32r-stub.o`; monitor/GDB sessions are key runtime signals.
