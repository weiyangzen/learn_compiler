# Research: sources/newlib-cygwin/libgloss/sparc_leon/asm-leon/contextswitch.h

## Purpose
- Defines the saved-thread context layout shared by C scheduler code and SPARC assembly context-switch routines.

## Important APIs/Data Structures
- Key APIs are `threadctx_t`, `thread_setjmp`, `thread_longjmp`, `_switch_to`, `fpustate_current`, and the `THREAD_JB_*` index constants for SP, PC, PSR, WIM, FPU context, frame pointer, and return register.

## Control Flow
- The header does not execute code; it fixes array offsets that `contextswitch.c` and `contextswitch_asm.S` must use identically when saving and restoring threads.

## Dependencies
- Depends on SPARC register-window semantics and on the assembly implementation of `_switch_to`; the context array is explicitly 8-byte aligned.

## Integration Points
- It is the ABI bridge between `kernel_thread.c`, `kernel_context.S`, and low-level setjmp/longjmp-style context transfer.

## Risks
- Changing any index or alignment breaks binary compatibility with assembly save/restore sequences, especially the paired SP/PC and PSR/WIM loads.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
