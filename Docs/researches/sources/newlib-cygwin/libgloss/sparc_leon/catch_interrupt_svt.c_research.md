# Research: sources/newlib-cygwin/libgloss/sparc_leon/catch_interrupt_svt.c

## Purpose
- Supports interrupt handler installation for the single-vector trap dispatcher extension table.

## Important APIs/Data Structures
- Defines `struct svt_trap_entry` locally and exports SVT low-level install logic through the same `lolevelirqinstall` surface.

## Control Flow
- It locates the relevant SVT table entry and writes branch/jump instructions that route a specific IRQ level to the supplied handler.

## Dependencies
- Depends on `trap_table`, `svt_trap_table_ext`, `svt_trap_table_ext_end`, and SPARC instruction encodings.

## Integration Points
- Integrates C interrupt registration with the SVT boot path in `locore_svt*.S`.

## Risks
- Vector patching must match the SVT dispatcher's table layout; mismatched entry sizes will patch the wrong trap path.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
