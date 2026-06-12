# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc/bits/sigcontextinfo.h

## Purpose
This file describes `sparc` signal ABI details: signal numbers, handler frame access, alternate-stack flags, or the saved machine context layout passed between the kernel and libc signal code.

## Important APIs/Data Structures
- Macros/constants: `SIGCONTEXT`, `SIGCONTEXT_EXTRA_ARGS`, `GET_PC`, `ADVANCE_STACK_FRAME`, `GET_STACK`, `GET_FRAME`, `CALL_SIGHANDLER`.

## Control Flow
There is no runtime control flow. Inclusion is guarded by preprocessor checks, then consumers see architecture constants, typedefs, structs, or inline assembly macros. Conditional blocks select feature-test, ABI, FPU, word-size, endian, or PIC variants at compile time.

## Dependencies
Direct includes: None found in this file. External coupling: the architecture register ABI and exact saved-state offsets shared with assembly, public libc headers that include this private architecture header.

## Integration Points
Included indirectly by standardized public headers such as `<sys/mman.h>`, `<sys/shm.h>`, `<fenv.h>`, `<setjmp.h>`, `or <sys/socket.h>` after feature-test macros have been applied.

## Risks
ABI drift: constants, type widths, or struct padding must match the Linux kernel and historical uClibc public ABI exactly. Feature-test or architecture conditionals can expose different values to different translation units if compiler target macros are wrong.

## Test/Build Signals
Compile a minimal `sparc` translation unit including the corresponding public header and verify no conflicting typedef or macro values appear.
