# Research: sources/newlib-cygwin/libgloss/sparc_leon/regwin_patch.c

## Purpose
Installs and removes a self-modifying hook in the register-window overflow handler by patching the first overflow return-sequence instructions and flushing the instruction cache.

## Important APIs/Data Structures
- Functions: `install_winoverflow_hook`, `uninstall_winoverflow_hook`.

## Control Flow
Installation refuses a second hook, saves the original three overflow instructions, overwrites them with `sethi`, `jmp`, and `nop` encoding for the hook function, flushes I-cache, and records installed state. Uninstall restores the saved instructions and flushes I-cache again.

## Dependencies
- Includes: `asm-leon/leon.h`, `asm-leon/leonstack.h`, `asm-leon/asmmacro.h`.
- Depends on LEON/SPARC headers and hardware conventions such as AMBA PnP records, PSR/WIM registers, trap tables, or GPTIMER MMIO depending on the file.

## Integration Points
- Integrated into the SPARC LEON bare-metal libgloss runtime and trap table support; C code, startup code, or interrupt paths call these symbols directly.

## Risks
- Most behavior is hardware- and ABI-sensitive; incorrect constants, trap-table wiring, register-window state, or MMIO base addresses can fail before ordinary diagnostics are available.
- Self-modifying code assumes exact instruction layout and requires a correct I-cache flush; concurrent trap execution during patching would be dangerous.
- The file has no local unit-test harness in the source itself; validation is through target build/link and runtime smoke tests.

## Test/Build Signals
- Build signal: assemble/compile with SPARC LEON headers and macros; runtime signal is successful boot/trap handling, AMBA discovery, timer operation, or no-cache memory access on LEON hardware/simulator.
