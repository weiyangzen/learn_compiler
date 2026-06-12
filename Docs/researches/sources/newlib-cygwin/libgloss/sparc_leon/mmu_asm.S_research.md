# Research: sources/newlib-cygwin/libgloss/sparc_leon/mmu_asm.S

## Purpose
- Provides default SRMMU fault trap handlers for LEON builds with MMU trap entries.

## Important APIs/Data Structures
- Defines `__srmmu_fault` and `__srmmu_fault_svt`.

## Control Flow
- The handlers provide a low-level trap target for MMU faults, typically stopping or falling into error handling rather than recovering.

## Dependencies
- Depends on SPARC trap dispatch and the symbols referenced from locore/SVT trap tables.

## Integration Points
- Integrated into trap tables so instruction/data MMU faults have a defined target.

## Risks
- A placeholder fault handler is suitable for simple bare-metal use but gives little diagnostic or recovery behavior for real MMU faults.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
