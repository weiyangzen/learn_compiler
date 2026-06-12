# Research: sources/newlib-cygwin/libgloss/sparc_leon/regwinflush.S

## Purpose
Provides trap-call helpers for flushing SPARC register windows and manipulating interrupt/trap state. It also exposes C-callable wrappers `leonbare_enable_traps`, `leonbare_disable_traps`, and `leonbare_flush_windows`.

## Important APIs/Data Structures
- Assembly/global labels: `_lb_spillglobals`, `_lb_issideflush`, `leonbare_enable_traps`, `leonbare_disable_traps`, `leonbare_flush_windows`, `__flush_windows_svt`, `__flush_windows`, `_irqcall_flush_windows`, `__irqcall_disableirq`, `__irqcall_disableirq_svt`, `__irqcall_svt`, `__irqcall`.
- Macros/constants include `_SV`, `_RS`.

## Control Flow
Flush calls save/restore through all register windows with traps enabled as needed; the irqcall trap handler dispatches syscall IDs for interrupt disable, interrupt restore, supervisor/user transitions, and window flushing before returning through `rett`.

## Dependencies
- Includes: `asm-leon/leon.h`, `asm-leon/leonstack.h`, `asm-leon/asmmacro.h`.
- Depends on LEON/SPARC headers and hardware conventions such as AMBA PnP records, PSR/WIM registers, trap tables, or GPTIMER MMIO depending on the file.

## Integration Points
- Integrated into the SPARC LEON bare-metal libgloss runtime and trap table support; C code, startup code, or interrupt paths call these symbols directly.

## Risks
- Most behavior is hardware- and ABI-sensitive; incorrect constants, trap-table wiring, register-window state, or MMIO base addresses can fail before ordinary diagnostics are available.
- The file has no local unit-test harness in the source itself; validation is through target build/link and runtime smoke tests.

## Test/Build Signals
- Build signal: assemble/compile with SPARC LEON headers and macros; runtime signal is successful boot/trap handling, AMBA discovery, timer operation, or no-cache memory access on LEON hardware/simulator.
