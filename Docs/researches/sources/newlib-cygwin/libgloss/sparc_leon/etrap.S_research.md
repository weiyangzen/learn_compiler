# Research: sources/newlib-cygwin/libgloss/sparc_leon/etrap.S

## Purpose
- Builds full trap frames for non-fast LEON trap entry.

## Important APIs/Data Structures
- Exports `leonbare_trapsetup` and uses register-window/FPU frame macros.

## Control Flow
- It stores `pt_regs`, optionally links an FPU frame through `fpustate_current`, handles invalid register-window masks by spilling a window, and returns on a new trap stack.

## Dependencies
- Depends on `leonstack.h`, `winmacros.h`, `_nwindows_min1`, `_SOFT_FLOAT`, and `_FLAT` build modes.

## Integration Points
- Called from interrupt/trap entry code before dispatching into C handlers that expect `struct leonbare_pt_regs`.

## Risks
- Trap-frame offsets and WIM rotation are fragile; mistakes lead to corrupted nested trap returns.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
