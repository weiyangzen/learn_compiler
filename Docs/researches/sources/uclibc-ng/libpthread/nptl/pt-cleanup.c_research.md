# Research: sources/uclibc-ng/libpthread/nptl/pt-cleanup.c

## Purpose
Implements cleanup-handler execution up to a target jump frame during pthread cancellation or longjmp-style unwinding.

## Important APIs/Data Structures
Exports hidden `__pthread_cleanup_upto(__jmp_buf target, char *targetframe)`. It walks `THREAD_SELF->cleanup`, a chain of `_pthread_cleanup_buffer` records.

## Control Flow
The function computes an adjusted stack origin from `stackblock + stackblock_size`, walks cleanup buffers while `_JMPBUF_UNWINDS_ADJ` says they are above/below the target frame depending on stack growth direction, invokes each cleanup routine with its argument, stops at the target frame boundary, and stores the remaining cleanup-chain head back in TLS.

## Dependencies
Depends on `pthreadP.h`, setjmp definitions, `jmpbuf-unwind.h`, TLS access macros, and architecture stack growth macros.

## Integration Points
Used by pthread cancellation/unwind support to run cleanup handlers registered by pthread cleanup push/pop APIs and by libc cleanup interfaces declared in `pthreadP.h`.

## Risks
Stack-direction and adjusted-address comparisons are architecture-sensitive. Calling too many or too few cleanup handlers corrupts cancellation semantics and can leak locks or resources.

## Test/Build Signals
Tests should cover cleanup handler ordering, cancellation through nested frames, longjmp interactions, and architectures with both stack-growth configurations where supported.
