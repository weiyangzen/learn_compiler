# Research: sources/valgrind/coregrind/m_gdbserver/valgrind-low-arm.c

## Purpose
`valgrind-low-arm.c` implements the ARM 32-bit low-level target adapter. It exposes ARM core, CPSR, and VFP registers to GDB and maps them to `VexGuestARMState`.

## Important APIs/data structures
- `regs[]` defines `r0` through `r12`, `sp`, `lr`, `pc`, placeholder zero-size slots preserving historic register numbering, `cpsr`, `d0` through `d31`, and `fpscr`.
- `expedite_regs[]` reports `r11`, `sp`, and `pc` quickly on stops.
- `get_pc` and `set_pc` access the GDB-visible `pc`.
- `transfer_register` maps GDB register order to ARM VEX fields, including core registers, CPSR helpers, VFP registers, and FPSCR.
- `target_xml` returns ARM VFP XML descriptions with or without Valgrind shadow registers.
- `target_get_dtv` computes the DTV location from the ARM thread register field.

## Control flow
`arm_init_architecture` installs `low_target`. During register transfer, the adapter converts absolute register numbers into a normal/shadow register set and a per-set ARM register number, then transfers individual fields with `VG_(transfer)`. Unsupported placeholder registers stay zero-sized and are skipped by higher-level register sizing.

## Dependencies
The file uses `server.h`, `target.h`, `regdef.h`, `regcache.h`, `valgrind_low.h`, Valgrind thread state, and VEX ARM guest-state layout and helper routines.

## Integration points
`target.c` selects this file under `VGA_arm`. `server.h` also declares `thumb_pc`, which is relevant to ARM PC interpretation in the surrounding gdbserver code, while this file supplies the raw register-level PC access.

## Risks
The zero-size placeholder registers are compatibility-sensitive because `cpsr` must remain at the expected GDB register number. ARM/Thumb PC details can be subtle if consumers expect bit tagging rather than normalized register contents. TLS DTV lookup depends on ARM pthread layout assumptions.

## Test/build signals
Validation should include `info registers` on ARM, stepping through ARM and Thumb code, VFP register reads, CPSR visibility, shadow-register mode, inferior calls using `sp`, and GDB TLS variable lookup.
