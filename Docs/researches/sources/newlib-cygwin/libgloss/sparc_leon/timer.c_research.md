# Research: sources/newlib-cygwin/libgloss/sparc_leon/timer.c

## Purpose
Maintains a sorted timer-event queue and programs LEON GPTIMER channels for runtime timers and alarms.

## Important APIs/Data Structures
- Functions: `settimer`, `Timer_getTimer1`, `Timer_getTimer2`.
- Local/declared structs include `timerevent`, `timeval`, `timerevent`.

## Control Flow
`addtimer` disables traps, inserts the event into the global tail queue sorted by expiration time, then restores trap state. `settimer` compares queued expirations with `do_gettimeofday`, programs GPTIMER channel 1 for future events, or removes expired events and invokes their handlers under trap protection.

## Dependencies
- Includes: `sys/types.h`, `sys/time.h`, `sys/errno.h`, `asm-leon/leon.h`, `asm-leon/irq.h`, `asm-leon/timer.h`, `asm-leon/leoncompat.h`.
- Depends on LEON/SPARC headers and hardware conventions such as AMBA PnP records, PSR/WIM registers, trap tables, or GPTIMER MMIO depending on the file.

## Integration Points
- Integrated into the SPARC LEON bare-metal libgloss runtime and trap table support; C code, startup code, or interrupt paths call these symbols directly.

## Risks
- Most behavior is hardware- and ABI-sensitive; incorrect constants, trap-table wiring, register-window state, or MMIO base addresses can fail before ordinary diagnostics are available.
- The file has no local unit-test harness in the source itself; validation is through target build/link and runtime smoke tests.

## Test/Build Signals
- Build signal: assemble/compile with SPARC LEON headers and macros; runtime signal is successful boot/trap handling, AMBA discovery, timer operation, or no-cache memory access on LEON hardware/simulator.
