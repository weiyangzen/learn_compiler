# Research: sources/newlib-cygwin/libgloss/sparc_leon/kernel_thread.c

## Purpose
- Implements LEON bare-thread lifecycle: create, initialize stack/context, start wrapper, exit, suspend, resume, and result handling.

## Important APIs/Data Structures
- Uses `leonbare_thread_t`, `threadctx_t`, stack-frame constants, newlib `_reent`, queue helpers, and context-switch APIs.

## Control Flow
- Thread creation allocates/initializes a thread object and stack, seeds register-window/context fields, inserts queues, and later a wrapper invokes the thread function and terminates it.

## Dependencies
- Depends on queue macros, context switch, kernel/debug headers, stack/trap layouts, IRQ state, and newlib reentrancy.

## Integration Points
- Connects user-supplied thread functions to the scheduler and per-thread libc reentrancy state.

## Risks
- Initial stack frame construction is ABI-sensitive; wrong offsets or insufficient stack size fail only when the new thread first runs.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
