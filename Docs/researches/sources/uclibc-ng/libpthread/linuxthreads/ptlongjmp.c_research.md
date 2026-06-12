# Research: sources/uclibc-ng/libpthread/linuxthreads/ptlongjmp.c

## Purpose
Wraps `siglongjmp` and `longjmp` so jumping out of frames also runs pthread cleanup handlers and clears signal-handler state when appropriate.

## Important APIs/Data Structures
Defines `pthread_cleanup_upto`, `siglongjmp`, `and longjmp. Uses per-thread cleanup chain p_cleanup`, `p_in_sighandler`, `CURRENT_STACK_FRAME`, `_JMPBUF_UNWINDS`, and libc longjmp entry points.

## Control Flow
Before delegating to libc's longjmp, `pthread_cleanup_upto` walks the current thread's cleanup buffer chain while each cleanup frame is unwound by the target jump buffer. It stops if stack-direction checks show the cleanup record is below/above the current frame incorrectly, invokes each cleanup routine, updates `p_cleanup`, and clears `p_in_sighandler` if the jump exits that handler frame.

## Dependencies
Depends on `pthread.h`, `internals.h`, `<bits/stackinfo.h>`, `and <jmpbuf-unwind.h>`.

## Integration Points
Works with cancellation cleanup macros and signal wrappers in `signals.c`/`pthread.c`, preserving cleanup semantics across nonlocal jumps.

## Risks
Stack direction and jump-buffer unwind tests are architecture-sensitive. Incorrect cleanup traversal can double-run handlers, skip required cleanup, or corrupt the per-thread cleanup chain.

## Test/Build Signals
Test cleanup handlers around `longjmp` and `siglongjmp`, jumps out of signal handlers, and builds on both stack-growth directions where supported.
