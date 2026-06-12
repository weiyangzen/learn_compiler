# Research: sources/newlib-cygwin/libgloss/sparc_leon/nocache.S

## Purpose
Exports LEON no-cache load helpers and write-through store helpers for 8-, 16-, and 32-bit accesses. The assembly uses LEON cache-miss ASI loads for device or uncached memory access paths.

## Important APIs/Data Structures
- Assembly/global labels: `leonbare_leon23_loadnocache`, `leonbare_leon23_loadnocache16`, `leonbare_leon23_loadnocache8`, `leonbare_leon3_loadnocache`, `leonbare_leon3_loadnocache16`, `leonbare_leon3_loadnocache8`, `leonbare_leon23_storenocache`, `leonbare_leon23_storenocache16`, `leonbare_leon23_storenocache8`.

## Control Flow
Control flow is direct and hardware-facing: public entry points read or write LEON runtime state, MMIO registers, trap state, or assembly labels, then return without dynamic allocation.

## Dependencies
- Includes: `asm-leon/elfmacro.h`, `asm-leon/leon.h`, `asm-leon/leonstack.h`, `asm-leon/contextswitch.h`, `asm-leon/winmacros.h`, `asm-leon/leonbare_kernel.h`.
- Depends on LEON/SPARC headers and hardware conventions such as AMBA PnP records, PSR/WIM registers, trap tables, or GPTIMER MMIO depending on the file.

## Integration Points
- Integrated into the SPARC LEON bare-metal libgloss runtime and trap table support; C code, startup code, or interrupt paths call these symbols directly.

## Risks
- Most behavior is hardware- and ABI-sensitive; incorrect constants, trap-table wiring, register-window state, or MMIO base addresses can fail before ordinary diagnostics are available.
- The file has no local unit-test harness in the source itself; validation is through target build/link and runtime smoke tests.

## Test/Build Signals
- Build signal: assemble/compile with SPARC LEON headers and macros; runtime signal is successful boot/trap handling, AMBA discovery, timer operation, or no-cache memory access on LEON hardware/simulator.
