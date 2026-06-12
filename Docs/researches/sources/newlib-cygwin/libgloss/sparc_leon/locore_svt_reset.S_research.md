# Research: sources/newlib-cygwin/libgloss/sparc_leon/locore_svt_reset.S

## Purpose
- Provides the hard-reset entry for single-vector trap-table builds.

## Important APIs/Data Structures
- Exports `_hardreset` and `_hardreset_svt_real`/`__hardreset_svt` symbols.

## Control Flow
- The reset path transfers control into the SVT startup sequence and installs the expected trap-base behavior.

## Dependencies
- Depends on SVT locore dispatcher symbols and linker reset-vector placement.

## Integration Points
- Integrated when the runtime uses SVT trap dispatch and needs reset code compatible with that table.

## Risks
- A reset linkage mismatch can install the wrong trap table or skip CPU initialization.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
