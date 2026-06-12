# Research: sources/newlib-cygwin/libgloss/sparc_leon/gettimeofday.c

## Purpose
- Implements LEON jiffies-based wall-clock time, timer interrupt setup, and newlib `gettimeofday`/`settimeofday` support.

## Important APIs/Data Structures
- Defines `wall_jiffies`, `tick_nsec`, `tick_usec`, `leonbare_hz`, `do_timer`, `leonbare_tick`, `leonbare_alarm`, `leonbare_clock_custom`, `leonbare_init_ticks`, `do_gettimeofday`, `gettimeofday`, and `settimeofday`.

## Control Flow
- Timer init locates/configures LEON3 GPTIMER, installs chained IRQ actions, and enables IRQs; each tick advances `jiffies_64`, updates `xtime`, resets timers, and invokes optional ticker callbacks.

## Dependencies
- Depends on system time headers, `elfmacro.h`, `leon.h`, `irq.h`, `jiffies.h`, `param.h`, and AMBA/LEON3 timer globals.

## Integration Points
- Connects hardware timer interrupts to newlib time APIs, scheduler tick callbacks, and `clock_custom`.

## Risks
- Time reads rely on interrupt races being controlled; split IRQ/shared IRQ timer modes and `force_noalarm`/`nodotimer` flags can change behavior significantly.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
