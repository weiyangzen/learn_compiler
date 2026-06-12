# Research: sources/uclibc-ng/libc/sysdeps/linux/powerpc/bits/syscalls.h

## Purpose
Defines architecture syscall ABI glue: syscall-number mapping, inline or assembly syscall invocation, errno/error detection, and assembler entry helpers. This file is a powerpc syscall macros component; its externally visible details are the constants, layouts, symbols, and calling-convention rules listed below.

## Important APIs/Data Structures
Detected preprocessor definitions: `_BITS_SYSCALLS_H`, `INLINE_VSYSCALL`, `INTERNAL_VSYSCALL`, `INTERNAL_VSYSCALL_NO_SYSCALL_FALLBACK`, `HAVE_CLOCK_GETRES_VSYSCALL`, `HAVE_CLOCK_GETTIME_VSYSCALL`, `INTERNAL_VSYSCALL_NCS`, `INTERNAL_SYSCALL_DECL`, `INTERNAL_SYSCALL_NCS`, `INTERNAL_SYSCALL_ERROR_P`, `INTERNAL_SYSCALL_ERRNO`, `LOAD_ARGS_0`, `LOAD_ARGS_1`, `LOAD_ARGS_2`, `LOAD_ARGS_3`, `LOAD_ARGS_4`, `LOAD_ARGS_5`, `LOAD_ARGS_6`, `plus 7 more. Direct includes: errno.h`.

## Control Flow
Wrappers load the syscall number, place arguments in ABI registers, trap into the kernel, test for the architecture negative-error range, and either return the raw result or branch to errno handling.

## Dependencies
This file depends on direct includes listed above, feature-test and architecture configuration macros, libc errno machinery. Within the restricted source set, the closest peer dependencies are files from the same `powerpc` sysdeps directory and matching `bits/` or `sys/` ABI headers.

## Integration Points
Consumed by generated syscall wrappers, hand-written assembly stubs, and inline syscall users throughout libc.

## Risks
PowerPC risks are dominated by register-save offsets, condition register and link register handling, endianness variants, kernel syscall conventions, and FPU/e500 feature conditionals. Syscall wrappers are sensitive to register order, negative errno ranges, and clobber lists.

## Test/Build Signals
Build an powerpc uClibc-ng configuration that includes this path and treats assembler warnings as failures where applicable. Run syscall wrapper tests under the target emulator or hardware, including both successful calls and forced errno paths.
