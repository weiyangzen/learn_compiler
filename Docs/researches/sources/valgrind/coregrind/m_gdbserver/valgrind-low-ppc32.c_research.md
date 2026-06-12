# Research: sources/valgrind/coregrind/m_gdbserver/valgrind-low-ppc32.c

## Purpose
`valgrind-low-ppc32.c` implements the 32-bit PowerPC low-level adapter. It exposes GPRs, FPRs, PC and control registers, AltiVec registers, VSCR, and VRSAVE to GDB while mapping supported values to `VexGuestPPC32State`.

## Important APIs/data structures
- `regs[]` defines `r0` through `r31`, `f0` through `f31`, `pc`, `msr`, `cr`, `lr`, `ctr`, `xer`, `fpscr`, Linux-style `orig_r3`, `trap`, `vr0` through `vr31`, `vscr`, and `vrsave`.
- `expedite_regs[]` prioritizes `r1` and `pc`.
- `get_pc`/`set_pc` use `pc`.
- `transfer_register` maps GDB order to PPC32 VEX fields and helper-managed condition/XER state.
- `target_xml` returns PowerPC XML files, including shadow-register variants.
- `target_get_dtv` computes the PowerPC DTV pointer location.

## Control flow
The adapter is installed by `ppc32_init_architecture`. Register transfer handles normal and shadow sets, then switches on the per-set register number. Some fields are directly copied, while compound registers such as condition register and XER require VEX helper get/put routines.

## Dependencies
The file depends on shared gdbserver infrastructure, register definitions, `valgrind_low.h`, Valgrind thread state, and VEX PPC32 guest-state helpers.

## Integration points
`target.c` selects this adapter under `VGA_ppc32`. XML descriptions must align with the register table, and the DTV hook participates in generic TLS resolution.

## Risks
Some registers declared for GDB compatibility, such as `msr`, `orig_r3`, and `trap`, are not modeled or only partly modeled. Vector register layout must remain consistent with GDB XML. Incorrect stack-pointer register number would affect stack-growth notifications in `target.c`; this file identifies `r1` as the stack pointer.

## Test/build signals
Useful runtime coverage includes GDB register dumps, PC/LR/CTR changes, condition-register and XER reads/writes, AltiVec register display, inferior calls using `r1`, shadow-register mode, and TLS variable lookup.
