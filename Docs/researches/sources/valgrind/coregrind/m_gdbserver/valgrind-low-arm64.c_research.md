# Research: sources/valgrind/coregrind/m_gdbserver/valgrind-low-arm64.c

## Purpose
`valgrind-low-arm64.c` implements the AArch64 low-level gdbserver target. It presents AArch64 general, PC/status, SIMD/floating-point, FPSR, and FPCR registers to GDB and transfers them to `VexGuestARM64State`.

## Important APIs/data structures
- `regs[]` defines `x0` through `x30`, `sp`, `pc`, `cpsr`, `v0` through `v31`, `fpsr`, and `fpcr`.
- `expedite_regs[]` prioritizes `x29`, `sp`, and `pc`.
- `get_pc` and `set_pc` operate on the `pc` register.
- `transfer_register` maps each GDB register to the corresponding ARM64 VEX guest-state field.
- `target_xml` returns AArch64 Linux XML descriptions with or without Valgrind shadow register sets.
- `target_get_dtv` computes DTV address from the AArch64 thread pointer state.

## Control flow
`arm64_init_architecture` copies the static `low_target` into the target operation table. Register transfers divide the absolute register number by the per-set register count to identify normal versus shadow state, then switch on the ARM64 register number.

## Dependencies
The file uses the shared gdbserver headers, register cache definitions, `valgrind_low.h`, Valgrind thread state, and VEX ARM64 guest-state layout.

## Integration points
`target.c` selects this adapter under `VGA_arm64`. Its XML names must match the AArch64 target description files used by GDB, and its DTV hook plugs into `valgrind_get_tls_addr`.

## Risks
The file contains disabled XML-selection code guarded by `#if 0`, so changing XML naming requires careful cleanup. SIMD register ordering and 128-bit sizes must match GDB's XML descriptions. TLS support inherits hardcoded pthread-layout assumptions from the DTV calculation.

## Test/build signals
Runtime validation should cover AArch64 GDB attachment, `info registers`, SIMD register reads/writes, PC writes and stepping, shadow-register mode, and TLS variable lookup.
