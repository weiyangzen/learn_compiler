# Research: sources/newlib-cygwin/libgloss/sparc_leon/catch_interrupt_mvt.c

## Purpose
- Installs low-level interrupt vector entries for the multi-vector trap-table mode.

## Important APIs/Data Structures
- Exports `mvtlolevelirqinstall` and `lolevelirqinstall`.

## Control Flow
- For IRQ levels 1 through 14, it writes a `sethi`, `jmpl`, and two `nop` instructions into the trap-table slot derived from `locore_readtbr()`.

## Dependencies
- Depends on `locore_readtbr`, SPARC instruction encodings, and writable trap-table memory.

## Integration Points
- Allows C code to patch trap vectors when running with the multi-vector trap table.

## Risks
- Patching live trap slots requires cache coherency and correct slot addressing; invalid IRQ numbers are rejected except IRQ 15/NMI remains unsupported.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
