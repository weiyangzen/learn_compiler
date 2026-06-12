# Research: sources/newlib-cygwin/libgloss/spu/linux_syscalls.c

## Purpose
Implements `__linux_syscall`, the lower-level SPU Linux syscall bridge using `stop 0x2104` and `struct spu_syscall_block` return/error conventions.

## Important APIs/Data Structures
- Functions: `__linux_syscall`.

## Control Flow
The bridge builds an inline stop-function vector for `stop 0x2104`, passes the syscall block address, executes it, then maps Linux negative errno returns in `nr_ret` to `errno` and `-1`.

## Dependencies
- Includes: `sys/linux_syscalls.h`, `errno.h`.
- Depends on SPU local-store pointer conventions and, for JSRE wrappers, the PPE assisted-call runtime behind `__send_to_ppe`.
- Depends on `sys/linux_syscalls.h` for syscall numbers and `struct spu_syscall_block`.

## Integration Points
- Integrated as a libc syscall or runtime symbol in SPU `libgloss.a`; newlib calls this symbol when application code uses the corresponding POSIX API.

## Risks
- The file has no local unit-test harness in the source itself; validation is through target build/link and runtime smoke tests.

## Test/Build Signals
- Build signal: `sources/newlib-cygwin/libgloss/spu/Makefile.in` compiles `.c`, `.s`, and `.S` files and archives wrapper objects into `libgloss.a`.
- Runtime signal: successful SPU execution depends on PPE assist handling of the JSRE or Linux stop codes and correct errno/result writeback.
