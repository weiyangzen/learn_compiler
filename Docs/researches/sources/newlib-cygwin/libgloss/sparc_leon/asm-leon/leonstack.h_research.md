# Research: sources/newlib-cygwin/libgloss/sparc_leon/asm-leon/leonstack.h

## Purpose
- Defines SPARC LEON trap-frame, stack-frame, FPU-frame, and register-window layout constants shared by C and assembly.

## Important APIs/Data Structures
- Important structures/macros include `struct leonbare_pt_regs`, stack frame offsets, saved window sizes, FPU window structures, and register save/restore layout constants.

## Control Flow
- No runtime flow occurs; assembly trap handlers use these offsets to build frames that C interrupt handlers can inspect.

## Dependencies
- Depends on SPARC ABI register-window layout and is included by trap, IRQ, and context-switch code.

## Integration Points
- It is the structural bridge between `irqtrap*.S`, `etrap*.S`, `contextswitch_asm.S`, and C handlers receiving `struct leonbare_pt_regs`.

## Risks
- Any mismatch between these offsets and assembly macros corrupts saved registers or returns to invalid trap PCs.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
