# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc/bits/sigcontext.h

## Purpose
This file describes `sparc` signal ABI details: signal numbers, handler frame access, alternate-stack flags, or the saved machine context layout passed between the kernel and libc signal code.

## Important APIs/Data Structures
- Structs: `sigcontext`.

## Control Flow
There is no runtime control flow. Inclusion is guarded by preprocessor checks, then consumers see architecture constants, typedefs, structs, or inline assembly macros. Conditional blocks select feature-test, ABI, FPU, word-size, endian, or PIC variants at compile time.

## Dependencies
Direct includes: `bits/wordsize.h`. External coupling: the architecture register ABI and exact saved-state offsets shared with assembly, public libc headers that include this private architecture header.

## Integration Points
Included indirectly by standardized public headers such as `<sys/mman.h>`, `<sys/shm.h>`, `<fenv.h>`, `<setjmp.h>`, `or <sys/socket.h>` after feature-test macros have been applied.

## Risks
ABI drift: constants, type widths, or struct padding must match the Linux kernel and historical uClibc public ABI exactly.

## Test/Build Signals
Compile a minimal `sparc` translation unit including the corresponding public header and verify no conflicting typedef or macro values appear. Layout-sensitive structs should be checked with sizeof/offsetof tests against kernel UAPI expectations or existing ABI baselines.
