# Research: sources/valgrind/coregrind/m_gdbserver/valgrind-low-riscv64.c

## Purpose
`valgrind-low-riscv64.c` implements the RISC-V 64-bit low-level target adapter. It exposes integer registers, PC, floating-point registers, and floating-point control/status registers to GDB and maps them to `VexGuestRISCV64State`.

## Important APIs/data structures
- `regs[]` defines ABI-named integer registers (`zero`, `ra`, `sp`, `gp`, `tp`, temporaries, saved registers, arguments), `pc`, floating-point registers (`ft*`, `fs*`, `fa*`), a zero-size hole, `fflags`, `frm`, and `fcsr`.
- `expedite_regs[]` prioritizes `sp` and `pc`.
- `get_pc` and `set_pc` use `pc`.
- `transfer_register` maps GDB-visible registers to RISC-V VEX fields.
- `target_xml` returns RISC-V XML descriptions, including shadow-register variants.
- `target_get_dtv` calculates DTV from the RISC-V thread pointer register.

## Control flow
`riscv64_init_architecture` installs `low_target`. Register fetch/store follows the common absolute-register split and switch dispatch. The zero-size hole keeps GDB register numbering aligned with expected target descriptions while avoiding a transfer for that slot.

## Dependencies
The file depends on shared gdbserver headers, `valgrind_low.h`, register definitions/cache helpers, Valgrind thread state, and VEX RISC-V guest-state layout.

## Integration points
`target.c` selects this adapter under `VGA_riscv64`. Its XML descriptions and register numbering must stay aligned with GDB's RISC-V target model, and `target_get_dtv` supports generic TLS address resolution.

## Risks
RISC-V floating-point control fields are split in GDB-visible form, so `fflags`, `frm`, and `fcsr` coherence must be preserved by the VEX mapping. The zero register should remain immutable semantically even if transfer code maps a field. The register hole is numbering-sensitive.

## Test/build signals
Validation should include RISC-V GDB attach, integer and floating-point register dumps, PC and `sp` writes, floating-point status/control visibility, shadow-register mode, and TLS variable lookup.
