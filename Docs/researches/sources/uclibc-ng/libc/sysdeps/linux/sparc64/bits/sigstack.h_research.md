# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/bits/sigstack.h

## Purpose
Provides SPARC64 libc internal `<bits/sigstack.h>` ABI definitions that back public headers while matching Linux/SPARC64 kernel values and uClibc type conventions.

## Important APIs/Data Structures
Key macros/constants: `SS_ONSTACK=SS_ONSTACK`, `SS_DISABLE=SS_DISABLE`, `MINSIGSTKSZ=4096`, `SIGSTKSZ=16384. Data structures/types include sigaltstack`, `sigstack`.

## Control Flow
There is no runtime control flow in this header. Compile-time consumers include the constants, typedefs, structures, or inline assembly macros and rely on their binary layout matching the SPARC ABI.

## Dependencies
Has no explicit include dependency beyond the enclosing uClibc build rules and assembler/compiler defaults.

## Integration Points
Included indirectly by public libc headers such as `<fcntl.h>`, `<signal.h>`, `<sys/stat.h>`, `<sys/types.h>`, or syscall wrappers; applications should not include it directly unless the guard permits it.

## Risks
Trap numbers and syscall error polarity must match the running SPARC Linux ABI. Public binary layouts must stay synchronized with Linux/SPARC64 kernel UAPI and uClibc feature-test visibility rules.

## Test/Build Signals
Compile representative public headers that include this bits/sys header under the relevant feature-test macros. ABI checks should compare structure sizes, offsets, constants, and syscall flag values against kernel headers for SPARC64/SPARC.
