# Research: sources/newlib-cygwin/libgloss/sparc_leon/locore_var.S

## Purpose
- Defines weak reset hooks and core CPU-version/window-count globals for non-SVT builds.

## Important APIs/Data Structures
- Exports `_hardreset_custom_weak_dummy`, `_hardreset_custom_weak`, `_cleanregs_custom_weak`, `_hardreset_custom_svt_weak`, `_nwindows`, `_nwindows_min1`, `_nwindows_min2`, and `_leon_version`.

## Control Flow
- No active algorithm runs except weak dummy returns; data symbols provide constants consumed by trap and context-switch code.

## Dependencies
- Depends on linker weak aliases and the configured LEON register-window count/version values.

## Integration Points
- Provides shared globals read by `leon.h`, `contextswitch_asm.S`, `etrap*.S`, and cache/version-selection code.

## Risks
- Wrong `_nwindows` values break WIM rotation and register-window spill logic across traps and context switches.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
