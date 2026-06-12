# Research: sources/newlib-cygwin/libgloss/sparc_leon/irqinstall.S

## Purpose
- Provides an assembly helper to read the SPARC trap base register.

## Important APIs/Data Structures
- Exports `locore_readtbr`.

## Control Flow
- The routine reads `%tbr` and returns it to C callers.

## Dependencies
- Depends only on privileged SPARC register access.

## Integration Points
- Used by interrupt vector installation code to find the active trap table before patching entries.

## Risks
- If called from an environment where `%tbr` is not readable or trap tables are not writable, later vector patching will fail.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
