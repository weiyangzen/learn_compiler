# Research: sources/uclibc-ng/libc/sysdeps/linux/xtensa/bits/sigcontextinfo.h

## Purpose

Provides macros for architecture-independent signal handling code to access Xtensa signal context fields.

## Important APIs/Data Structures

Defines `SIGCONTEXT`, `SIGCONTEXT_EXTRA_ARGS`, `GET_PC`, `GET_FRAME`, `GET_STACK`, and `CALL_SIGHANDLER`.

## Control Flow

Macros expand in signal-dispatch code to pass the right arguments and extract PC/frame/stack from `struct sigcontext`.

## Dependencies

Depends on the names and layout in `bits/sigcontext.h`.

## Integration Points

Integrated with generic libc signal trampoline/handler dispatch code.

## Risks

Incorrect accessor macros make debuggers, backtraces, or signal handlers see wrong interrupted state.

## Test/Build Signals

Signals are signal-handler compile tests and runtime validation of handler arguments and PC/stack extraction.
