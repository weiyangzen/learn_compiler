# Research: sources/uclibc-ng/libc/sysdeps/linux/bfin/bits/sigcontextinfo.h

## Purpose
Defines bfin private libc `<bits/...>` ABI constants, types, or inline helpers for `sigcontextinfo`, matching Linux kernel and compiler expectations for this architecture.

## Important APIs / Data Structures
Key macros/constants: `SIGCONTEXT`, `SIGCONTEXT_EXTRA_ARGS`, `GET_PC`, `GET_FRAME`, `GET_STACK`, `CALL_SIGHANDLER`.

## Control Flow
There is no runtime branch flow; preprocessing selects constants and type layouts, and consumers compile those definitions into syscall wrappers, debuggers, signal code, or application-visible ABI structures.

## Dependencies
Dependencies are mostly implicit assembler, linker, compiler, and uClibc ABI conventions rather than C includes in this file.

## Integration Points
Included indirectly by public libc headers such as `<fcntl.h>`, `<sys/syscall.h>`, `<setjmp.h>`, or other architecture wrappers; applications usually consume it through those public headers.

## Risks
Context structures are sensitive to stack alignment, PC/LR placement, signal-mask handling, and floating-point state preservation. Signal restorer and mask layout must match kernel expectations exactly; mismatches usually fail only under signal delivery or threaded cancellation. Header constants and structure padding are ABI contracts; changing them can break binary compatibility even if C compilation still succeeds.

## Test / Build Signals
Build signal: compile or assemble this file as part of a uClibc-ng `bfin` target build. Header signal: preprocess representative consumers and compare emitted structure sizes, offsets, and constants against the kernel ABI for the target. Runtime signal: getcontext/makecontext/swapcontext tests with linked contexts and signal masks should round-trip register and stack state. No source-local test harness is present in the listed file.
