# Research: sources/newlib-cygwin/libgloss/or1k/util.c

## Purpose
Initializes OR1K runtime bookkeeping and provides critical-section helpers.

## Important APIs/Data Structures
Defines stack top/bottom globals, exception stack globals, multicore stack arrays, `_or1k_exception_level`, `_or1k_init`, `or1k_critical_begin`, and `or1k_critical_end`.

## Control Flow
`_or1k_init` allocates per-core stack pointer arrays and handler tables in multicore builds, initializes internal reentrancy storage, installs `_or1k_interrupt_handler` as exception-table entry 6, and initializes exception nesting levels. Critical-section helpers disable both interrupt and timer exceptions and later restore their saved bits.

## Dependencies
Depends on `_sbrk_r`, `or1k_numcores`, `or1k_interrupts_disable/restore`, `or1k_timer_disable/restore`, and internal table declarations.

## Integration Points
Called from `crt0.S` after stack layout is computed and before libc reentrancy/constructors. Supplies state used by exceptions, interrupts, timer, and multicore startup.

## Risks
Allocation failures are unchecked. The hard-coded exception-table entry 6 corresponds to external interrupt after subtracting the first two vectors; this must stay aligned with exception ID math.

## Test/Build Signals
Runtime boot tests should confirm handler tables are initialized, external interrupts dispatch, per-core stacks differ, and critical sections restore prior interrupt/timer states.
