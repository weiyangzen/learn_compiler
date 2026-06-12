# Research: sources/uclibc-ng/libc/sysdeps/linux/nds32/bits/sigcontextinfo.h

## Purpose
Provides NDS32 Linux-specific `<bits/...>` ABI constants, types, or feature declarations included by public libc headers.

## Important APIs/Data Structures
The important surface includes macros/constants `SIGCONTEXT`, `SIGCONTEXT_EXTRA_ARGS`, `GET_PC(ctx)`, `GET_FRAME(ctx)`, `GET_STACK(ctx)`, `CALL_SIGHANDLER(handler`, `signo`, `ctx); structures ucontext`.

## Control Flow
Consumers include this header, then preprocessor guards expose architecture constants, typedefs, structs, and inline macros without runtime control flow. It is reached through `<sys/ucontext.h>`.

## Dependencies
direct includes `<sys/ucontext.h>`; the `nds32` Linux kernel ABI and compiler predefined macros for that target.

## Integration Points
Integrated through public libc headers that include architecture `<bits/...>` fragments; applications normally do not include it directly unless the guard permits it.

## Risks
ABI drift against Linux kernel headers or compiler target definitions can change structure layout, constants, or register naming visible to applications.

## Test/Build Signals
Signals include header self-inclusion through the owning public header, cross-compile tests that inspect sizes/constants, and ABI comparison against the target Linux headers.
