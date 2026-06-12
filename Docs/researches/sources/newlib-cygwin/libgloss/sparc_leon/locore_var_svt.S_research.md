# Research: sources/newlib-cygwin/libgloss/sparc_leon/locore_var_svt.S

## Purpose
- Defines the SVT-specific weak hard-reset custom hook.

## Important APIs/Data Structures
- Provides `_hardreset_custom_svt_weak_dummy` and weak linkage for `_hardreset_custom_svt_weak`.

## Control Flow
- The default hook returns immediately; platform code can override it to adjust SVT reset behavior.

## Dependencies
- Depends on assembler weak/set directives and reset code calling the weak hook.

## Integration Points
- Called by default reset flow before or during trap-base setup to let board code customize SVT handling.

## Risks
- Custom SVT reset hooks execute extremely early, so clobbering live registers or trap-base state can stop boot.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
