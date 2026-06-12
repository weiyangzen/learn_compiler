# Research: sources/newlib-cygwin/libgloss/sparc_leon/contextswitch_asm.S

## Purpose
- Implements SPARC register-level thread context save and restore.

## Important APIs/Data Structures
- Exports `_switch_to`, `thread_setjmp`, and references `_do_thread_setjmp`, `_nwindows`, and `_nwindows_min1`.

## Control Flow
- `thread_setjmp` stores SP, PC, frame and input registers, PSR/WIM, then calls C setup; `_switch_to` flushes/saves windows and restores PSR, WIM, SP, and registers to resume a saved context.

## Dependencies
- Depends on `contextswitch.h` offsets, `leonstack.h` frame sizes, `winmacros.h`, and SPARC register-window rules.

## Integration Points
- This is the execution bridge used by `thread_longjmp` and scheduler context transfer.

## Risks
- Any offset drift against `threadctx_t` or incorrect window flushing can resume with corrupted stack/register state.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
