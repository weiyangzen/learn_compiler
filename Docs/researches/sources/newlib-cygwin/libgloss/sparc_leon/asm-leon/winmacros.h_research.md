# Research: sources/newlib-cygwin/libgloss/sparc_leon/asm-leon/winmacros.h

## Purpose
- Defines SPARC register-window save/restore and trap-frame assembly macros.

## Important APIs/Data Structures
- Exports macros for storing/restoring register windows, globals, trap registers, and fast trap frames used by `etrap*.S`, `irqtrap*.S`, and context switch code.

## Control Flow
- Macro expansion emits load/store sequences at fixed offsets from SPARC stack and trap frame pointers.

## Dependencies
- Depends on `leonstack.h` offsets and SPARC register-window ABI.

## Integration Points
- It is the reusable assembly primitive layer behind trap setup, IRQ entry, and context switching.

## Risks
- Offset or clobber mistakes propagate into every trap path and can make failures appear far from the macro definition.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
