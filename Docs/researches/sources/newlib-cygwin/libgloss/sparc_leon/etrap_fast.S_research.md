# Research: sources/newlib-cygwin/libgloss/sparc_leon/etrap_fast.S

## Purpose
- Builds optimized trap frames for the fast IRQ/trap path.

## Important APIs/Data Structures
- Exports `leonbare_trapsetup_fast` and uses fast `PT_STORE_ALL_FAST` style macros plus FPU context updates.

## Control Flow
- The fast path disables FPU in the saved PSR, records IRQ PSR and last FPU context when needed, spills a register window if required, then switches to the trap frame stack.

## Dependencies
- Depends on `leonstack.h`, `winmacros.h`, `fpustate_current`, and the same `_SOFT_FLOAT`/`_FLAT` conditionals as the full trap setup.

## Integration Points
- Used by `irqtrap_fast.S` to reduce interrupt overhead while still producing C-visible trap frames.

## Risks
- Fast frame layout must match the fast return path exactly; missing saved globals are a known tradeoff in this optimized route.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
