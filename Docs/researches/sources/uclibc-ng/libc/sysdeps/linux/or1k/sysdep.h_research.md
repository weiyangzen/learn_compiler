# Research: sources/uclibc-ng/libc/sysdeps/linux/or1k/sysdep.h

## Purpose
Defines architecture syscall ABI glue: syscall-number mapping, inline or assembly syscall invocation, errno/error detection, and assembler entry helpers. This file is a or1k syscall macros component; its externally visible details are the constants, layouts, symbols, and calling-convention rules listed below.

## Important APIs/Data Structures
Detected preprocessor definitions: `_LINUX_OR1K_SYSDEP_H`, `SYS_ify`, `L`, `ret_ERRVAL`, `ret_NOERRNO`, `DO_CALL`, `ASM_SIZE_DIRECTIVE`, `ENTRY`, `END`, `syscall_error`, `REGSIZE. Direct includes: common/sysdep.h`, `sys/syscall.h`, `errno.h. Callable symbols or assembly labels: name`.

## Control Flow
Wrappers load the syscall number, place arguments in ABI registers, trap into the kernel, test for the architecture negative-error range, and either return the raw result or branch to errno handling.

## Dependencies
This file depends on direct includes listed above, feature-test and architecture configuration macros, Linux syscall number headers, libc errno machinery. Within the restricted source set, the closest peer dependencies are files from the same `or1k` sysdeps directory and matching `bits/` or `sys/` ABI headers.

## Integration Points
Consumed by generated syscall wrappers, hand-written assembly stubs, and inline syscall users throughout libc.

## Risks
OR1K risks center on exact kernel/user ABI parity for register numbers, SPR bit definitions, and signal/core-file layouts; drift breaks debuggers and low-level context manipulation. Syscall wrappers are sensitive to register order, negative errno ranges, and clobber lists.

## Test/Build Signals
Build an or1k uClibc-ng configuration that includes this path and treats assembler warnings as failures where applicable. Run syscall wrapper tests under the target emulator or hardware, including both successful calls and forced errno paths.
