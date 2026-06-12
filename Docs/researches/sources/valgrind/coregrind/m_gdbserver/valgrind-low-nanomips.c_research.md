# Research: sources/valgrind/coregrind/m_gdbserver/valgrind-low-nanomips.c

## Purpose
`valgrind-low-nanomips.c` implements the nanoMIPS low-level gdbserver target. It exposes a compact register set for nanoMIPS and maps it to `VexGuestNANOMIPSState`.

## Important APIs/data structures
- `regs[]` defines `r0` through `r31`, `status`, `badvaddr`, `cause`, and `pc`.
- `expedite_regs[]` prioritizes `r29` and `pc`.
- `get_pc` and `set_pc` operate on the `pc` register.
- `getUInt` provides endian-aware instruction reads but is marked unused in this file.
- `transfer_register` maps GDB registers to nanoMIPS VEX state fields.
- `target_xml` returns nanoMIPS target XML, including shadow variants.
- `target_get_dtv` reports no usable DTV support by returning `NULL`.

## Control flow
`nanomips_init_architecture` installs the static operation table. Register transfers split absolute register numbers into register-set and local-register components, then transfer supported fields. Status, bad-address, and cause registers are declared for GDB compatibility but are not modeled through VEX fields.

## Dependencies
The file uses shared gdbserver headers, `valgrind_low.h`, register definitions/cache helpers, Valgrind thread state, VEX nanoMIPS guest layout, and endian macros.

## Integration points
`target.c` selects this adapter under `VGA_nanomips`. Unlike MIPS32/MIPS64, this file does not implement branch-delay breakpoint adjustment or TLS DTV lookup, so those higher-level features either use generic behavior or report unsupported.

## Risks
The reduced register set lacks FPU and several special registers present in MIPS32/MIPS64 adapters. `target_get_dtv` returning `NULL` means GDB TLS queries cannot be satisfied for nanoMIPS. The unused instruction reader suggests possible future breakpoint-adjustment work but currently provides no behavior.

## Test/build signals
Tests should include nanoMIPS GDB attachment, core register read/write, PC modification and stepping, shadow-register mode, graceful failure of TLS address queries, and compatibility with the selected nanoMIPS XML descriptions.
