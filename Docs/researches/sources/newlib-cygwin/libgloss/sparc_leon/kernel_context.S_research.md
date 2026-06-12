# Research: sources/newlib-cygwin/libgloss/sparc_leon/kernel_context.S

## Purpose
- Performs low-level bare-kernel thread context switching and stop handling.

## Important APIs/Data Structures
- Exports `_leonbare_kernel_switchto` and `_leonbare_Stop` using `FUNC_EXPORT`/`FUNC_BEGIN` macros.

## Control Flow
- The switch routine saves the outgoing thread context fields, loads the incoming context, updates SPARC PSR/WIM/register windows, and resumes the target thread; stop enters a halted path.

## Dependencies
- Depends on `elfmacro.h`, `leonbare_kernel.h` structure offsets, and SPARC register-window instructions.

## Integration Points
- Called by C scheduler code when `LEONBARE_KR_CURRENT` changes to `LEONBARE_KR_NEXT`.

## Risks
- Structure-offset drift against `struct leonbare_thread_ctx` is fatal because assembly stores directly into those fields.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
