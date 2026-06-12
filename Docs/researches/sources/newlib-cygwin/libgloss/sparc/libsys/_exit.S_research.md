# Research: sources/newlib-cygwin/libgloss/sparc/libsys/_exit.S

## Purpose
This file implements the SPARC libsys `_exit` system call wrapper.

## Important APIs/Data Structures
It exports `_exit` through `ASM_SYMBOL(_exit)` and uses `SYS_exit` and `SYSCALL_TRAP` from `syscallasm.h`.

## Control Flow
The wrapper moves the exit syscall number into `%g1`, executes the configured trap, and if control returns, emits a zero word as an illegal instruction fallback.

## Dependencies
It includes `syscallasm.h`, which selects symbol spelling, trap number, section directives, and syscall constants for SVR4 versus non-SVR4 targets.

## Integration Points
`libsys-crt0.S` ultimately calls this low-level exit path after `main`/`exit` handling.

## Risks
It assumes the host OS or monitor terminates the process on the trap. If not, the illegal instruction is the last-resort stop mechanism.

## Test/Build Signals
Build signals are assembly under both SVR4 and non-SVR4 macro modes. Runtime checks should confirm the target exits with the expected status rather than continuing.
