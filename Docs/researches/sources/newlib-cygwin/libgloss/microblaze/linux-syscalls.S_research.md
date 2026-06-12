# Research: sources/newlib-cygwin/libgloss/microblaze/linux-syscalls.S

## Purpose
Assembly Linux syscall veneers for MicroBlaze.

## Important APIs/Data Structures
Defines macros `FUNC`, `GLOBAL`, `SIZE`, and syscall wrappers for `brk`, `exit`, `read`, `write`, `open`, `close`, `lseek`, `fstat`, `unlink`, `getpid`, `kill`, and `rt_sigaction`.

## Control Flow
Each wrapper loads the Linux syscall number from `linux-syscalls.h`, invokes the MicroBlaze Linux syscall instruction path, and returns to the caller.

## Dependencies
Depends on Linux MicroBlaze syscall ABI and `linux-syscalls.h`.

## Integration Points
Backs MicroBlaze Linux CRT and C syscall wrappers.

## Risks
Syscall numbering must match the target kernel ABI. Error/errno conversion must align with newlib expectations.

## Test/Build Signals
Simple Linux-target programs should perform read/write/open and exit successfully under the kernel or emulator.
