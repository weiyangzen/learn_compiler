# Research: sources/newlib-cygwin/libgloss/sparc_leon/locore_clean.S

## Purpose
- Provides a weak register-cleaning hook used during early reset.

## Important APIs/Data Structures
- Exports `_cleanregs_libgloss` and weak/default clean-register symbols.

## Control Flow
- The default routine is effectively a no-op or register wash placeholder, returning to reset code.

## Dependencies
- Depends only on SPARC assembler/linker weak symbol behavior.

## Integration Points
- Called by `locore.S` reset flow, with board-specific code able to override the weak hook.

## Risks
- If a custom cleaner clobbers startup registers unexpectedly, reset flow can branch to the wrong address.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
