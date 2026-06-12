# Research: sources/newlib-cygwin/libgloss/bfin/basiccrt.S

## Purpose
This is the full-featured Blackfin startup file for board/runtime configurations. It initializes processor state, exception vectors, stacks, BSS, optional clocking, constructors, argv, and the application entry.

## Important APIs/Data Structures
Entry symbols vary by core: `__start`, `__coreb_start`, or `__core1_start`. Internal routines include `__unknown_exception_occurred`, optional `__pll_set_system_clocks`, optional `__pll_set_system_vco`, and core-local `__coreb_memset`/`__core1_memset`. It references many linker symbols: stack ends, BSS ranges, `__init`, `__fini`, `_atexit`, `_main`, `_coreb_main`, `_core1_main`, `_exit`, and argv storage labels.

## Control Flow
Startup applies selected anomaly workarounds, clears loop and DAG length registers, clears test-command registers, initializes the event vector table, installs a default exception handler, and arranges IVG15 to continue execution in supervisor mode. It sets supervisor/user stacks, clears BSS with `memset` or core-local memset, enables the cycle counter, optionally adjusts PLL clocks for supported LP Blackfin parts, enables interrupts, transitions out of reset interrupt state, calls profiling/init/fini hooks where enabled, sets up argc/argv, calls the appropriate main function, and exits.

## Dependencies
It includes `<sys/platform.h>`, `<cplb.h>`, and `<sys/anomaly_macros_rtl.h>`, plus `<sys/pll.h>` when clock setup is enabled. It depends on processor MMR symbols such as `EVT0`, `SYSCFG`, `PLL_CTL`, `PLL_DIV`, `SIC_IWR`, and anomaly macros.

## Integration Points
`Makefile.inc` compiles this file into multiple startup objects for different processors, SDRAM modes, and secondary cores. It integrates with linker scripts that define memory sections and stack/BSS symbols.

## Risks
This code is highly hardware-specific. Wrong CPU defines, stack symbols, core selection, or anomaly macros can produce bad startup state. PLL changes are board-clock dependent. The default exception handler loops forever, so missing exception support is visible only as a hang.

## Test/Build Signals
Build signals include successful assembly for bf532, bf561, SDRAM, and core variants. Runtime signals include BSS zeroing, valid stacks, constructor/destructor registration, correct `main` dispatch, and stable clock/interrupt behavior on target or simulator.
