# Research: sources/newlib-cygwin/libgloss/sparc_leon/rtrap_fast.S

## Purpose
Implements LEON trap-return assembly that restores processor state, handles pending scheduler callbacks, repairs register-window state, and returns with `rett`. The fast variant also has explicit FPU-owner/current-state handling when soft-float is not used.

## Important APIs/Data Structures
- Assembly/global labels: `_nwindows_min1`, `_nwindows`, `leonbare_trapreturn_fast`, `schedule_callback`, `didusefpu`.
- Macros/constants include `t_psr`, `t_pc`, `t_npc`, `t_wim`, `twin_tmp1`, `glob_tmp`, `curptr`.

## Control Flow
The return path optionally calls `schedule_callback`, restores FPU ownership state when compiled with hardware floating point, checks whether the restored PSR would return to an invalid window, repairs WIM/window contents if necessary, reloads saved processor registers, then executes `jmp`/`rett` to the saved PC/NPC.

## Dependencies
- Includes: `asm-leon/leonstack.h`, `asm-leon/winmacros.h`.
- Depends on LEON/SPARC headers and hardware conventions such as AMBA PnP records, PSR/WIM registers, trap tables, or GPTIMER MMIO depending on the file.

## Integration Points
- Integrated into the SPARC LEON bare-metal libgloss runtime and trap table support; C code, startup code, or interrupt paths call these symbols directly.

## Risks
- Most behavior is hardware- and ABI-sensitive; incorrect constants, trap-table wiring, register-window state, or MMIO base addresses can fail before ordinary diagnostics are available.
- The file has no local unit-test harness in the source itself; validation is through target build/link and runtime smoke tests.

## Test/Build Signals
- Build signal: assemble/compile with SPARC LEON headers and macros; runtime signal is successful boot/trap handling, AMBA discovery, timer operation, or no-cache memory access on LEON hardware/simulator.
