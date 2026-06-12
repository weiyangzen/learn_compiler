# Research: sources/newlib-cygwin/libgloss/m68k/simulator.S

## Purpose
M68K simulator syscall veneer mapping C library calls to simulator trap words.

## Important APIs/Data Structures
`_exit`, `read`, `write`, `open`, `close`, `brk`, `lseek`, `fstat`, `isatty`, `SYSCALL(x)`, `_cerror` branch target.

## Control Flow
Each function emits trap word `0x4afc` plus a syscall number, checks carry on returning calls, branches to `_cerror` on failure, and otherwise returns to the caller.

## Dependencies
Depends on `asm.h`, simulator trap ABI, and `_cerror` from `sim-errno.c`.

## Integration Points
Forms the syscall foundation used by the other M68K simulator C helpers and newlib stubs.

## Risks
Trap numbers and condition-code conventions must match the simulator exactly; `_exit` loops after trap to keep the debugger PC stable.

## Test/Build Signals
Build signal is an assembled `simulator.o`; runtime signal is successful host-backed file and console calls under the simulator.
