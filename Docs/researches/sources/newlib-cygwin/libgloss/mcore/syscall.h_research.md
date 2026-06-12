# Research: sources/newlib-cygwin/libgloss/mcore/syscall.h

## Purpose
Simulator syscall-number header for MCore.

## Important APIs/Data Structures
`SYS_read`, `SYS_write`, `SYS_open`, `SYS_close`, `SYS_unlink`, `SYS_lseek`, `SYS_times`, and related constants.

## Control Flow
Contains preprocessor definitions only, matching the GNU simulator ABI described in `syscalls.S`.

## Dependencies
Depends on no runtime code; included by syscall assembly or consumers needing syscall numbers.

## Integration Points
Documents and centralizes trap numbers for the simulator backend.

## Risks
Numbers must remain synchronized with simulator expectations and `syscalls.S` stubs.

## Test/Build Signals
Build signal is successful preprocessing of syscall assembly.
