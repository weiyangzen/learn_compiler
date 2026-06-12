# Research: sources/newlib-cygwin/libgloss/mep/sim-crt0.S

## Purpose
Common MeP startup implementation for simulator, no-vector, SDRAM, and hardware variants.

## Important APIs/Data Structures
Exports `_start`, optionally `_reset`, `_exit`, `__invoke_init_section`, `__invoke_fini_section`, `_exception_table`, and `_interrupt_table`. Defines cache helpers `__enable_icache` and `__enable_dcache`, plus `_exit_in_progress`.

## Control Flow
Initializes frame pointer, stack from `__stack_table`, global/thread pointers, exception and interrupt vectors, instruction/data caches, BSS/SBSS/far BSS, interrupts, constructors, `main(0,0,0)`, and `exit`. `_exit` prevents recursive finalization, runs fini once, then either loops for `NOSIM` or emits simulator `SYS_exit`.

## Dependencies
Depends on `syscall.h`, linker symbols (`__stack_table`, `__sdabase`, `__tpbase`, `__bss_start`, `_end`, etc.), `memset`, `main`, `exit`, and handler symbols from `handlers.c`.

## Integration Points
Central startup for all MeP CRT wrapper files. Provides vector tables consumed by reset/vector placement and default handlers.

## Risks
Heavy preprocessor variant control (`NOVEC`, `NOSIM`, `UseSDRAM`) can produce very different boot behavior. Cache/vector register programming is hardware-sensitive.

## Test/Build Signals
Boot tests should verify BSS clearing, constructors, vector dispatch, cache enablement, and correct simulator vs hardware exit behavior.
