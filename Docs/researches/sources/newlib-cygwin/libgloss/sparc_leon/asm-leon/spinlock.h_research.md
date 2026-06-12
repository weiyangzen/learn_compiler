# Research: sources/newlib-cygwin/libgloss/sparc_leon/asm-leon/spinlock.h

## Purpose
- Defines raw spinlock and read/write lock primitives using LEON/SPARC atomic byte operations.

## Important APIs/Data Structures
- Defines `raw_spinlock_t`, `raw_rwlock_t`, `__RAW_SPIN_LOCK_UNLOCKED`, `__RAW_RW_LOCK_UNLOCKED`, `__raw_spin_lock`, `__raw_spin_trylock`, and `__raw_spin_unlock`.

## Control Flow
- Lock acquisition loops on `ldstuba [%addr]1` until it stores a nonzero lock byte; trylock performs one atomic byte swap; unlock stores zero.

## Dependencies
- Depends on SPARC inline assembly, ASI 1 cache-miss/atomic semantics, and memory clobbers for ordering.

## Integration Points
- Can back low-level synchronization where simple IRQ disabling is insufficient, although `leonbare_kernel.h` currently wraps its SMP spinlock macros separately.

## Risks
- Busy-waiting in interrupt-disabled or single-core preempted contexts can deadlock; the inline assembly is target-specific and not host-testable.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
