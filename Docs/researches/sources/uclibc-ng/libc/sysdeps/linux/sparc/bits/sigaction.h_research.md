# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc/bits/sigaction.h

## Purpose
This file describes `sparc` signal ABI details: signal numbers, handler frame access, alternate-stack flags, or the saved machine context layout passed between the kernel and libc signal code.

## Important APIs/Data Structures
- Macros/constants: `sa_handler`, `sa_sigaction`, `SA_NOCLDSTOP`, `SA_NOCLDWAIT`, `SA_SIGINFO`, `SA_ONSTACK`, `SA_RESTART`, `SA_INTERRUPT`, `SA_NOMASK`, `SA_ONESHOT`, `SA_NODEFER`, `SA_RESETHAND`, `SA_STACK`, `SIG_BLOCK`, `SIG_UNBLOCK`, `SIG_SETMASK`.
- Structs: `sigaction`.

## Control Flow
There is no runtime control flow. Inclusion is guarded by preprocessor checks, then consumers see architecture constants, typedefs, structs, or inline assembly macros. Conditional blocks select feature-test, ABI, FPU, word-size, endian, or PIC variants at compile time.

## Dependencies
Direct includes: None found in this file. External coupling: public libc headers that include this private architecture header.

## Integration Points
Included indirectly by standardized public headers such as `<sys/mman.h>`, `<sys/shm.h>`, `<fenv.h>`, `<setjmp.h>`, `or <sys/socket.h>` after feature-test macros have been applied.

## Risks
ABI drift: constants, type widths, or struct padding must match the Linux kernel and historical uClibc public ABI exactly. Feature-test or architecture conditionals can expose different values to different translation units if compiler target macros are wrong.

## Test/Build Signals
Compile a minimal `sparc` translation unit including the corresponding public header and verify no conflicting typedef or macro values appear. Layout-sensitive structs should be checked with sizeof/offsetof tests against kernel UAPI expectations or existing ABI baselines.
