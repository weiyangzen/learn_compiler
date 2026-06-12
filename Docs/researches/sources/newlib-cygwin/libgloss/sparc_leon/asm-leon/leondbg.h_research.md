# Research: sources/newlib-cygwin/libgloss/sparc_leon/asm-leon/leondbg.h

## Purpose
- Declares the low-level debug printf interface for LEON bare-metal code.

## Important APIs/Data Structures
- Exports `dbgleon_printf(const char *fmt, ...)` for non-assembler C code.

## Control Flow
- No control flow is implemented here; formatted output is supplied by console/debug implementation files.

## Dependencies
- Depends on a linked implementation of `dbgleon_printf`, typically in console debug support.

## Integration Points
- Feeds `leonbare_debug.h` so kernel debug macros can print without depending on full stdio initialization.

## Risks
- Using formatted output in traps or critical sections can deadlock or distort timing if the console backend is not ready.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
