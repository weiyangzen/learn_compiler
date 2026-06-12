# Research: sources/newlib-cygwin/libgloss/sparc_leon/pnpinit_simple.c

## Purpose
Provides a minimal `pnpinit` fallback that assigns hard-coded LEON peripheral base addresses without scanning AMBA Plug and Play tables.

## Important APIs/Data Structures
- Functions: `pnpinit`.

## Control Flow
Control flow is direct and hardware-facing: public entry points read or write LEON runtime state, MMIO registers, trap state, or assembly labels, then return without dynamic allocation.

## Dependencies
- Includes: `asm-leon/amba.h`, `asm-leon/lambapp.h`, `string.h`.
- Depends on LEON/SPARC headers and hardware conventions such as AMBA PnP records, PSR/WIM registers, trap tables, or GPTIMER MMIO depending on the file.

## Integration Points
- Integrated into the SPARC LEON bare-metal libgloss runtime and trap table support; C code, startup code, or interrupt paths call these symbols directly.

## Risks
- Most behavior is hardware- and ABI-sensitive; incorrect constants, trap-table wiring, register-window state, or MMIO base addresses can fail before ordinary diagnostics are available.
- The file has no local unit-test harness in the source itself; validation is through target build/link and runtime smoke tests.

## Test/Build Signals
- Build signal: assemble/compile with SPARC LEON headers and macros; runtime signal is successful boot/trap handling, AMBA discovery, timer operation, or no-cache memory access on LEON hardware/simulator.
