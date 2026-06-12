# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/xtensa/pthreaddef.h

## Purpose

`pthreaddef.h` provides Xtensa pthread ABI constants and an inline thread-exit syscall hook.

## Important APIs/Data Structures

Important definitions are `STACK_ALIGN`, `MINIMAL_REST_STACK`, `TCB_ALIGNMENT`, `CURRENT_STACK_FRAME`, and `__exit_thread_inline(val)`.

## Control Flow

There is no runtime control flow except macro expansion. Thread creation and stack setup consume the alignment/minimum values; thread exit can inline `INLINE_SYSCALL(exit, 1, val)`.

## Dependencies

It depends on compiler support for `__builtin_frame_address` and on `INLINE_SYSCALL` from the pthread/sysdep environment.

## Integration Points

The header feeds architecture-specific pthread stack allocation, TCB placement, and low-level thread termination paths.

## Risks

Incorrect alignment or minimal stack size can corrupt call frames or leave insufficient stack after guard and descriptor allocation. The inline exit macro assumes the syscall ABI is available at the include site.

## Test/Build Signals

Signals are successful Xtensa pthread builds and runtime tests that create/join threads with small stacks and exit from worker threads cleanly.
