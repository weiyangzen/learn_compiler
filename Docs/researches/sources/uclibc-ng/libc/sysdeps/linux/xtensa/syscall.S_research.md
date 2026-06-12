# Research: sources/uclibc-ng/libc/sysdeps/linux/xtensa/syscall.S

## Purpose

Implements the generic variadic `syscall` function for Xtensa.

## Important APIs/Data Structures

Exports `syscall`; it accepts a syscall number and arguments using the C ABI and rearranges them into Linux Xtensa syscall registers before executing `syscall`.

## Control Flow

The routine shifts arguments from function-call registers into kernel syscall registers, invokes the instruction, tests the Linux error range, and returns or sets errno through the common pseudo error path.

## Dependencies

Depends on `sysdep.h`, Xtensa syscall register conventions, and `SYSCALL_ERROR_HANDLER` macros.

## Integration Points

Integrated with applications and libc code that call `syscall(2)` directly rather than using named wrappers.

## Risks

Argument shuffling errors are high impact because this is the escape hatch for arbitrary syscalls, especially 5- and 6-argument calls.

## Test/Build Signals

Signals are assembly success and tests using `syscall` for simple calls like `getpid` plus error cases and multi-argument syscalls.
