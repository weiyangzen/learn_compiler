# Research: sources/newlib-cygwin/libgloss/m68k/sim-errno.c

## Purpose
Error bridge used by M68K simulator syscall stubs when the trap returns with carry set.

## Important APIs/Data Structures
`_cerror(int e)` and external `__errno()`.

## Control Flow
The trap wrapper branches here on error, stores the simulator errno value in the current errno slot, and returns `-1` to the C caller.

## Dependencies
Depends on newlib's `__errno` accessor and the assembly syscall convention in `simulator.S`.

## Integration Points
Integrates all M68K simulator calls that check condition codes after `SYSCALL`.

## Risks
A mismatch between simulator error numbering and newlib errno values would be surfaced here; there is no validation of `e`.

## Test/Build Signals
Build signal is a small C object linked with `simulator.o`; runtime signal is POSIX-style `-1` plus `errno` on failed simulated syscalls.
