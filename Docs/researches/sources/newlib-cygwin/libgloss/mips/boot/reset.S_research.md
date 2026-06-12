# Research: sources/newlib-cygwin/libgloss/mips/boot/reset.S

## Purpose
Generic reset vector and early boot sequence for MIPS libgloss targets. It initializes CP0, caches, TLB, copies the program from flash to RAM when needed, and transfers control to `_start`.

## Important APIs/data structures
Exports `__reset_vector`, `__cpu_init`, boot exception vector labels, and debug exception handling. Uses weak hooks `__init_l23cache_cached`, `__boot_init_hook`, `__xip`, and `__boot_exit_hook`, plus linker symbols `__flash_app_start`, `__app_start`, `_edata`, and `_start`.

## Control flow
The reset vector jumps to `__cpu_init`. Initialization rejects NMI entry through UHI, calls CP0/cache/TLB setup routines, switches K0 cacheability through a KSEG1 trampoline, optionally copies code/data to RAM, sets `ErrorEPC` to `_start`, and uses `eret`. If `_start` returns, it reports exit through UHI and spins.

## Dependencies
Depends on `<mips/regdef.h>`, `<mips/cpu.h>`, `<mips/asm.h>`, cache/TLB init routines supplied elsewhere, and linker placement of boot exception vectors.

## Integration points
This file is the root of bare-metal boot for non-predefined configuration. It hands off to `hal/crt0.S` or other `_start` implementations after hardware setup.

## Risks
Vector `.org` offsets must match the linker script. Copy-to-RAM assumes word-aligned ranges and KSEG address manipulation. Cacheability changes and CP0 hazards are target-sensitive.

## Test/build signals
A successful build must place `.reset` vectors at the expected offsets. Runtime smoke tests should verify reset, XIP and non-XIP boots, UHI failure reporting, and `_start` handoff.
