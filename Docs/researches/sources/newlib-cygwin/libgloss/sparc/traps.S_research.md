# Research: sources/newlib-cygwin/libgloss/sparc/traps.S

## Purpose
This file defines an abbreviated ERC32/SPARC trap table and early reset/startup trap handlers for standalone boot flows.

## Important APIs/Data Structures
It exports `_trap_table` and `hard_reset` through `SYM`, uses trap macros from `slite.h`, and references handlers such as `ercinit`, `no_fpu`, `win_overflow`, `win_underflow`, `trap_low`, and `win_flush`.

## Control Flow
The trap table maps reset, FPU, window overflow/underflow, software breakpoint, and window-flush traps to handlers while most entries become bad traps. `hard_reset` initializes PSR/WIM/Y/TBR, probes and clears FPU/IU registers, configures ERC32 RTC/watchdog/power registers, enables traps, and calls `start`.

## Dependencies
It includes `asm.h` and `slite.h`, and depends on ERC32 MEC register addresses, SPARC trap-table layout, register-window conventions, and startup symbol `start`.

## Integration Points
ERC32 startup and debugger libraries use this as the low-level exception substrate before higher-level runtime code installs its own vectors.

## Risks
The table is intentionally abbreviated because of boot PROM size constraints. Hard-coded MEC and stack constants make it target-specific; wrong trap entries can prevent boot or debugging.

## Test/Build Signals
Build signals are assembly and correct placement as first boot PROM code where required. Runtime validation should cover reset, FPU-probe path, window traps, breakpoint trap `0x81`, and handoff to `start`.
