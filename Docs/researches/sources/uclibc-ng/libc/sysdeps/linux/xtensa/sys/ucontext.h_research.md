# Research: sources/uclibc-ng/libc/sysdeps/linux/xtensa/sys/ucontext.h

## Purpose

Defines public Xtensa `ucontext_t`, `mcontext_t`, and register-set types.

## Important APIs/Data Structures

Uses `struct sigcontext` as `mcontext_t`, defines `gregset_t`, `fpregset_t`, and `struct ucontext` with flags, link, stack, signal mask, and machine context.

## Control Flow

No runtime flow exists; context assembly and signal handlers consume the layout.

## Dependencies

Depends on `<features.h>`, `<signal.h>`, and `<bits/sigcontext.h>`.

## Integration Points

Integrated with getcontext/setcontext/swapcontext/makecontext and signal handler third-argument contexts.

## Risks

Layout drift breaks assembly offsets and signal-context interoperability.

## Test/Build Signals

Signals are ucontext API compile/runtime tests and signal handler context inspection.
