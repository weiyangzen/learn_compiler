# Research: sources/valgrind/coregrind/m_gdbserver/valgrind-low-ppc64.c

## Purpose
`valgrind-low-ppc64.c` implements the 64-bit PowerPC low-level gdbserver target. It presents GPRs, FPR/VSX state, control registers, vector registers, and VSX extension halves to GDB while mapping them to `VexGuestPPC64State`.

## Important APIs/data structures
- `regs[]` defines `r0` through `r31`, `f0` through `f31`, `pc`, `msr`, `cr`, `lr`, `ctr`, `xer`, `fpscr`, `orig_r3`, `trap`, `vr0` through `vr31`, `vscr`, `vrsave`, and `vs0h` through `vs31h`.
- `expedite_regs[]` prioritizes `r1` and `pc`.
- `get_pc`/`set_pc` access `pc`.
- `transfer_register` maps GDB register numbers to VEX fields and handles CR/XER helper get/put.
- Endian-dependent `low_offset` and `high_offset` select the correct halves of VSR arrays for FPR and VSX presentation.
- `target_xml` selects PowerPC64 XML files, including Valgrind shadow variants.
- `target_get_dtv` computes DTV from the architecture thread pointer convention.

## Control flow
`ppc64_init_architecture` installs `low_target`. Register transfer computes register set, local register number, and endian-specific VSR offsets. GDB FPRs are fetched from the high portion of VSRs, vector registers from VSR32-VSR63, and VSX extension registers from the low halves of VSR0-VSR31.

## Dependencies
The file uses shared gdbserver headers, register cache definitions, `valgrind_low.h`, Valgrind thread state, VEX PPC64 guest state, VEX CR/XER helpers, and compile-time endian macros.

## Integration points
`target.c` selects this adapter for `VGA_ppc64be` and `VGA_ppc64le`. XML descriptions must represent the same split FPR/vector/VSX register model. TLS resolution depends on `target_get_dtv`.

## Risks
Endian half selection is a high-risk compatibility point for VSX values. Register case 82 maps to `guest_VSR40`, which should be reviewed against the surrounding sequence because the table position suggests `guest_VSR41`. Several compatibility registers (`msr`, `orig_r3`, `trap`) are not modeled. XML comments note VSX description limitations for older processors.

## Test/build signals
Tests should cover both big- and little-endian PPC64 builds, GDB display of FPRs, vector registers, and VSX registers, CR/XER writes, PC changes, stack-pointer behavior through `r1`, shadow-register XML mode, and TLS variable lookup.
