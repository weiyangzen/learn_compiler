# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/jmp-unwind.c

## Purpose
- Thread cancellation cleanup support for non-local jumps; it unwinds pthread cleanup handlers before jumping.

## Important APIs/Data Structures
- Defines the unwind helper around `jmp_buf`/cleanup state used by pthread cancellation and longjmp integration.

## Control Flow
- Walks cleanup state associated with the current thread and invokes pending handlers before transferring control to the saved jump target.

## Dependencies
- Depends on pthread private headers, setjmp/longjmp machinery, and thread cleanup buffer layout.

## Integration Points
- Connects cancellation cleanup stacks with libc jump unwinding semantics.

## Risks
- Incorrect cleanup ordering or jump buffer handling leaks locks/resources or corrupts thread control flow.

## Test/Build Signals
- Signals include cancellation cleanup tests, pthread_cleanup_push/pop with longjmp, and exception-like control-flow stress tests.
