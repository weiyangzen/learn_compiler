# Research: sources/valgrind/coregrind/m_gdbserver/valgrind-low-s390x.c

## Purpose
`valgrind-low-s390x.c` implements the s390x low-level gdbserver adapter. It exposes PSW address, general registers, access registers, floating-point control, floating/vector registers, and optional vector extension registers to GDB.

## Important APIs/data structures
- `regs[]` defines `pswm`, `pswa`, `r0` through `r15`, `acr0` through `acr15`, `fpc`, `f0` through `f15`, `orig_r2`, lower vector halves `v0l` through `v15l`, and full `v16` through `v31`.
- `expedite_regs[]` prioritizes `r14`, `r15`, and `pswa`.
- Dynamic `num_regs` is set at init based on vector-extension availability.
- `get_pc`/`set_pc` operate on `pswa`.
- `transfer_register` maps fields to `VexGuestS390XState`.
- `have_vx` checks `VEX_HWCAPS_S390X_VX`.
- `target_xml` selects generic or VX XML, with shadow variants.
- `target_get_dtv` reconstructs the thread pointer from access registers `a0`/`a1` and returns the DTV word.

## Control flow
`s390x_init_architecture` installs `low_target` and selects the register count. Register transfers use the dynamic count to support normal and shadow sets and avoid exposing VX registers when the hardware capability is absent.

## Dependencies
The file depends on shared gdbserver infrastructure, `valgrind_low.h`, register cache definitions, Valgrind thread state, VEX s390x guest-state layout, and `pub_core_machine.h` for hardware capability checks.

## Integration points
`target.c` selects this adapter under `VGA_s390x`. Target XML names must match whether VX registers are exposed. TLS lookup in `target.c` uses the DTV hook provided here.

## Risks
The dynamic register count must stay consistent with XML selection, or GDB register packets will be malformed. `pswm` and `orig_r2` are declared but not modeled as transfers. DTV pointer reconstruction from access registers is architecture-specific and sensitive to thread pointer layout.

## Test/build signals
Runtime coverage should include s390x systems with and without VX capability, GDB register dumps, vector register visibility, PC writes through `pswa`, stack behavior through `r15`, shadow-register mode, and TLS variable lookup.
