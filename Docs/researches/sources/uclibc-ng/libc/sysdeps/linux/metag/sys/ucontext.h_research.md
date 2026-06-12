# Research: sources/uclibc-ng/libc/sysdeps/linux/metag/sys/ucontext.h

## Purpose

This header defines the metag `ucontext_t` and machine-context structures used by signal handling and optional context switching APIs.

## Important APIs and Data Structures

Macros: `_SYS_UCONTEXT_H`, `NGREG`, `R0`, `R1`, `R2`, `R3`, `R4`, `R5`, `R6`, `R7`, `R8`, `R9`, `R10`, `R11`, `R12`, `R13`, `R14`, `R15.; typedefs: greg_t`, `gregset_t`, `fpregset_t`, `mcontext_t.; structs: ucontext`.; function declarations: none declared

## Control Flow

There is no runtime flow. The header conditionally exposes stack, signal-mask, general-register, floating-register, and machine-context fields according to feature macros and architecture ABI definitions.

## Dependencies

It depends on `<features.h>`, `<signal.h>`, `<bits/sigcontext.h>` or architecture register definitions, and kernel-compatible signal frame layouts.

## Integration Points

It integrates signal handlers using `SA_SIGINFO`, `getcontext/setcontext/swapcontext/makecontext where enabled`, `and assembly files that use generated offsets into ucontext_t`.

## Risks

Layout drift is the core risk. Assembly context files and kernel signal frames rely on exact offsets, register counts, and stack/signal-mask placement.

## Test/Build Signals

Build signals are public header inclusion tests and, for MIPS, context-function assembly using matching `ucontext_i.h` offsets. Runtime signals include signal handler context inspection and context API round trips.
