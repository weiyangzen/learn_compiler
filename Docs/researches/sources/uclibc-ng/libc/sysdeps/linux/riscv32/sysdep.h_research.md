# Research: sources/uclibc-ng/libc/sysdeps/linux/riscv32/sysdep.h

## Purpose
Defines architecture syscall ABI glue: syscall-number mapping, inline or assembly syscall invocation, errno/error detection, and assembler entry helpers. This file is a riscv32 syscall macros component; its externally visible details are the constants, layouts, symbols, and calling-convention rules listed below.

## Important APIs/Data Structures
Detected preprocessor definitions: `_LINUX_RISCV_SYSDEP_H`, `ENTRY`, `L`, `PSEUDO`, `PSEUDO_END`, `SYSCALL_ERROR_HANDLER`, `PSEUDO_NOERRNO`, `PSEUDO_END_NOERRNO`, `ret_NOERRNO`, `PSEUDO_ERRVAL`, `PSEUDO_END_ERRVAL`, `ret_ERRVAL`, `SYS_ify`, `HAVE_CLOCK_GETRES_VSYSCALL`, `HAVE_CLOCK_GETTIME_VSYSCALL`, `HAVE_GETTIMEOFDAY_VSYSCALL`, `HAVE_GETCPU_VSYSCALL. Direct includes: common/sysdep.h`, `sys/syscall.h`, `sys/asm.h`, `errno.h. Callable symbols or assembly labels: name`.

## Control Flow
Wrappers load the syscall number, place arguments in ABI registers, trap into the kernel, test for the architecture negative-error range, and either return the raw result or branch to errno handling.

## Dependencies
This file depends on direct includes listed above, feature-test and architecture configuration macros, Linux syscall number headers, libc errno machinery. Within the restricted source set, the closest peer dependencies are files from the same `riscv32` sysdeps directory and matching `bits/` or `sys/` ABI headers.

## Integration Points
Consumed by generated syscall wrappers, hand-written assembly stubs, and inline syscall users throughout libc.

## Risks
RISC-V 32-bit risks include ILP32 register sizing, stack alignment, syscall argument register mapping, floating-point ABI variants, and time64 or kernel ABI compatibility. Syscall wrappers are sensitive to register order, negative errno ranges, and clobber lists.

## Test/Build Signals
Build an riscv32 uClibc-ng configuration that includes this path and treats assembler warnings as failures where applicable. Run syscall wrapper tests under the target emulator or hardware, including both successful calls and forced errno paths.
