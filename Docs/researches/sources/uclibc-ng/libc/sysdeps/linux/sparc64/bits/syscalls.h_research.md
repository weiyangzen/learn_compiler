# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/bits/syscalls.h

## Purpose
Provides SPARC64 libc internal `<bits/syscalls.h>` ABI definitions that back public headers while matching Linux/SPARC64 kernel values and uClibc type conventions.

## Important APIs/Data Structures
Key macros/constants: `_BITS_SYSCALLS_H=#ifndef _SYSCALL_H`, `__SYSCALL_CLOBBERS=\`, `__SYSCALL_STRING=\`, `INTERNAL_SYSCALL_NCS`, `INTERNAL_SYSCALL_ERROR_P`, `INLINE_CLONE_SYSCALL`, `LOAD_ARGS_0`, `ASM_ARGS_0=#define LOAD_ARGS_1(o0) \`, `ASM_ARGS_1=ASM_ARGS_0`, `"r" (__o0)`, `LOAD_ARGS_2`, `ASM_ARGS_2=ASM_ARGS_1`, `"r" (__o1)`, `LOAD_ARGS_3`.

## Control Flow
There is no runtime control flow in this header. Compile-time consumers include the constants, typedefs, structures, or inline assembly macros and rely on their binary layout matching the SPARC ABI.

## Dependencies
Uses Linux syscall numbers `__NR_clone`.

## Integration Points
Included indirectly by public libc headers such as `<fcntl.h>`, `<signal.h>`, `<sys/stat.h>`, `<sys/types.h>`, or syscall wrappers; applications should not include it directly unless the guard permits it.

## Risks
Trap numbers and syscall error polarity must match the running SPARC Linux ABI. Public binary layouts must stay synchronized with Linux/SPARC64 kernel UAPI and uClibc feature-test visibility rules.

## Test/Build Signals
Compile representative public headers that include this bits/sys header under the relevant feature-test macros. ABI checks should compare structure sizes, offsets, constants, and syscall flag values against kernel headers for SPARC64/SPARC.
