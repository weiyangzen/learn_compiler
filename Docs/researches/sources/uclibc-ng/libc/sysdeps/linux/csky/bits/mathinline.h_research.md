# Research: sources/uclibc-ng/libc/sysdeps/linux/csky/bits/mathinline.h

## Purpose
Provides C-SKY GNU C inline math macros and inline functions, especially ISO C99 floating-point comparisons and FPU helper operations. The source is 453 lines / 15094 bytes and belongs to the C-SKY Linux/uClibc-ng architecture port subset requested for group_007339.

## Important APIs/Data Structures
- Important macros/constants: `isgreater(x`, `y) = \`, `isgreaterequal(x`, `y) = \`, `isless(x`, `y) = \`, `islessequal(x`, `y) = \`, `islessgreater(x`, `y) = \`, `isunordered(x`, `y) = \`, `__m81_u(x) = __CONCAT(__,x)`, `__m81_inline = static __inline`, `__m81_u(x) = x`, `__m81_inline = __inline`, `__m81_inline = extern __inline`, `__M81_MATH_INLINES = 1`, `__m81_defun(rettype`, `func`, `args) = \`, `__inline_mathop(func`, `op) = \`, `__inline_mathop1(float_type,func`, `op) = \`, `__inline_functions(float_type`, `s) = \`.

## Control Flow
There is no runtime control flow. The preprocessor includes this header from public libc headers or arch internals, exposes constants/types/macros, and conditionally selects definitions based on feature-test and architecture macros.

## Dependencies
- Undefines unsupported kernel numbers/features: `__inline_functions`, `__inline_forward`, `__inline_forward_c`.
- Depends on the csky Linux kernel ABI, uClibc-ng sysdeps include ordering, and the target assembler/compiler accepting the architecture-specific syntax..
- Header consumers depend on this file matching the kernel UAPI structure sizes, constants, and feature-test expectations..

## Integration Points
- Included indirectly by public libc headers such as setjmp.h, sys/syscall.h, sys/stat.h, fcntl.h, or architecture feature headers.

## Risks
- ABI drift is the main risk: changing field order, type width, signal/context constants, or feature macros can silently break applications and kernel interaction.

## Test/Build Signals
- Build signal: compile or assemble this file as part of the uClibc-ng csky sysdeps build with the target cross toolchain.
- Header signal: preprocess representative users of the corresponding public header and compare struct sizes/constants against kernel UAPI expectations.
