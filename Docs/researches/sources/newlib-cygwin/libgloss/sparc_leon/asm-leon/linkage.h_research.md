# Research: sources/newlib-cygwin/libgloss/sparc_leon/asm-leon/linkage.h

## Purpose
- Provides small linkage annotations and C/assembly compatibility definitions used by LEON headers.

## Important APIs/Data Structures
- For C, defines forced `__inline__`, `likely`, `unlikely`, `barrier`, and `gccalign8`; for assembly, defines `MCOUNT_SIZE`, `MCOUNT`, `ENTRY`, and `ENTRY_SIZE`.

## Control Flow
- No runtime flow is present; C macros influence optimization hints and assembler macros emit text-section function entry boilerplate.

## Dependencies
- Depends on GCC builtins/attributes for C and SPARC ELF assembler directives when `_ASM` is defined.

## Integration Points
- Integrated by low-level headers needing consistent branch prediction, alignment, barriers, or assembly entry labels.

## Risks
- `barrier()` maps to `__memory_barrier()`, so a missing compiler/runtime definition would surface as compile failure in users of this macro.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
