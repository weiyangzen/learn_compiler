# Research: sources/newlib-cygwin/libgloss/sparc_leon/regwin_slow.S

## Purpose
Implements SPARC register-window overflow and underflow trap handlers for LEON. The handlers rotate the WIM, spill or restore register windows to the stack, and return to the trapping save/restore instruction. This slow-path variant keeps the same externally visible trap symbols but is intended for the slower/window-safe trap-table path.

## Important APIs/Data Structures
- Assembly/global labels: `_nwindows_min1`, `_nwindows`, `__window_overflow_rettseq`, `__window_overflow_rettseq_ret`, `__window_overflow_slow1`, `__window_overflow_svt`, `__window_overflow`, `__window_underflow_svt`, `__window_underflow`.

## Control Flow
Overflow rotates the WIM to the next invalid window, enters the window to save, stores local/input registers to the stack, restores the trap window, and re-executes the trapping save. Underflow rotates WIM the opposite direction, restores saved stack registers, returns to the trap window, and re-executes restore.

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
