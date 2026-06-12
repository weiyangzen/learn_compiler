# Research: sources/uclibc-ng/libc/sysdeps/linux/powerpc/ioctl.c

## Purpose
Supplies the architecture ioctl syscall wrapper where calling convention or symbol plumbing differs from generic libc code. This file is a powerpc ioctl component; its externally visible details are the constants, layouts, symbols, and calling-convention rules listed below.

## Important APIs/Data Structures
Detected preprocessor definitions: `__NR___syscall_ioctl. Direct includes: stdarg.h`, `termios.h`, `unistd.h`, `sys/ioctl.h`, `sys/syscall.h. Named structs/unions/enums: termios. Callable symbols or assembly labels: _syscall3`, `switch. Visibility/alias annotations: ioctl`.

## Control Flow
The wrapper exposes the ioctl syscall with the architecture syscall number and three arguments, then relies on libc syscall macros for errno conversion.

## Dependencies
This file depends on direct includes listed above, Linux syscall number headers. Within the restricted source set, the closest peer dependencies are files from the same `powerpc` sysdeps directory and matching `bits/` or `sys/` ABI headers.

## Integration Points
Supplies libc `ioctl` plumbing and depends on Linux request/argument conventions defined in adjacent bits headers.

## Risks
PowerPC risks are dominated by register-save offsets, condition register and link register handling, endianness variants, kernel syscall conventions, and FPU/e500 feature conditionals. Syscall wrappers are sensitive to register order, negative errno ranges, and clobber lists.

## Test/Build Signals
Build an powerpc uClibc-ng configuration that includes this path and treats assembler warnings as failures where applicable. Run syscall wrapper tests under the target emulator or hardware, including both successful calls and forced errno paths.
