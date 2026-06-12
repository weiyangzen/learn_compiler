# Research: sources/uclibc-ng/libc/sysdeps/linux/xtensa/bits/sigcontext.h

## Purpose

Defines the Xtensa signal machine context structure exposed through signal frames.

## Important APIs/Data Structures

Provides `struct sigcontext` with saved PC, PS, loop registers, signal mask, and general registers as expected by Xtensa Linux.

## Control Flow

No runtime flow exists; signal delivery and ucontext code read/write this layout.

## Dependencies

Depends on Linux Xtensa signal frame ABI.

## Integration Points

Integrated with `<signal.h>`, `sys/ucontext.h`, signal handlers using `ucontext_t`, and context switching assembly.

## Risks

Wrong field offsets break signal-handler context inspection and `sigreturn` restoration.

## Test/Build Signals

Signals are signal delivery tests that inspect `ucontext_t` and return from handlers successfully.
