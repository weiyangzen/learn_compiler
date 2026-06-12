# Research: sources/uclibc-ng/libc/sysdeps/linux/frv/bits/setjmp.h

## Purpose
Defines or implements frv non-local jump context handling, including saved register layout and stack-unwind predicates for setjmp/longjmp. The source is 51 lines / 1885 bytes and belongs to the FR-V Linux/uClibc-ng architecture port with FDPIC support hooks subset requested for group_007339.

## Important APIs/Data Structures
- Important macros/constants: `_BITS_SETJMP_H = 1`, `__SETJMP_NUM_INT = 32		/* number of integer registers to save */`, `__SETJMP_NUM_DBL = 32		/* number of double registers to save */`, `__SETJMP_INT(x) = (x)`, `__SETJMP_DBL(x) = (__SETJMP_NUM_INT+(x))`, `__SETJMP_LR = (__SETJMP_NUM_INT+__SETJMP_NUM_DBL)`, `__SETJMP_SP = (__SETJMP_LR+1)`, `__SETJMP_FP = (__SETJMP_SP+1)`.

## Control Flow
There is no runtime control flow. The preprocessor includes this header from public libc headers or arch internals, exposes constants/types/macros, and conditionally selects definitions based on feature-test and architecture macros.

## Dependencies
- Depends on the frv Linux kernel ABI, uClibc-ng sysdeps include ordering, and the target assembler/compiler accepting the architecture-specific syntax..
- Header consumers depend on this file matching the kernel UAPI structure sizes, constants, and feature-test expectations..

## Integration Points
- Included indirectly by public libc headers such as setjmp.h, sys/syscall.h, sys/stat.h, fcntl.h, or architecture feature headers.
- Integrates with libc setjmp/longjmp APIs, signal-mask variants, and unwinding checks.

## Risks
- ABI drift is the main risk: changing field order, type width, signal/context constants, or feature macros can silently break applications and kernel interaction.
- The saved register set must match the public jmp_buf layout exactly; any mismatch breaks longjmp, cancellation, and stack-unwind decisions.

## Test/Build Signals
- Build signal: compile or assemble this file as part of the uClibc-ng frv sysdeps build with the target cross toolchain.
- Header signal: preprocess representative users of the corresponding public header and compare struct sizes/constants against kernel UAPI expectations.
- Runtime signal: exercise setjmp, sigsetjmp, longjmp return values, callee-saved register preservation, and stack-unwind predicates.
