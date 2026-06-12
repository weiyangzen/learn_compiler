# Research: sources/valgrind/coregrind/m_gdbserver/valgrind-low-amd64.c

## Purpose
`valgrind-low-amd64.c` is the AMD64 low-level adapter for the Valgrind GDB server. It defines GDB-visible AMD64 registers, maps them to `VexGuestAMD64State`, reports target XML files, handles PC access, and dynamically adjusts the register set for AVX support.

## Important APIs/data structures
- `regs[]` lists GPRs, `rip`, `eflags`, segment registers, x87 registers, SSE/XMM registers, `mxcsr`, Linux `orig_rax`, and AVX `ymm?h` upper halves.
- `expedite_regs[]` prioritizes `rbp`, `rsp`, and `rip` in stop replies.
- `dyn_num_regs` is either the full register table or shortened when AVX is unavailable.
- `get_pc` and `set_pc` access `rip` through register cache helpers.
- `transfer_register` maps register numbers to `VexGuestAMD64State` fields and handles x87 80-bit to VEX 64-bit conversions.
- `target_xml` selects Linux/CoreSSE and Valgrind-shadow XML variants, with AVX-specific files when supported.
- `target_get_dtv` derives DTV location from `guest_FS_CONST`.

## Control flow
`amd64_init_architecture` copies `low_target`, chooses `dyn_num_regs` based on `have_avx`, and publishes the dynamic count. Register fetch/store calls compute shadow set and register index using `dyn_num_regs`, then switch over GDB register order. Some registers are read-only or unimplemented and report no modification.

## Dependencies
The file depends on `server.h`, `target.h`, `regdef.h`, `regcache.h`, `valgrind_low.h`, `pub_core_threadstate.h`, `pub_core_machine.h`, and VEX AMD64 guest helpers such as `LibVEX_GuestAMD64_get_rflags`.

## Integration points
`target.c` selects this adapter under `VGA_amd64`. The register table and XML names must match the XML files in the same gdbserver directory. TLS lookup in `target.c` calls `target_get_dtv` when resolving GDB TLS queries.

## Risks
Register numbering changes when AVX is disabled, so XML selection and `dyn_num_regs` must remain aligned. Several architectural registers are intentionally not modeled by VEX (`cs`, `ss`, `ds`, `es`, `fs`, `orig_rax`, parts of x87 state), which can limit GDB fidelity. Floating-point conversion between x87 80-bit and VEX 64-bit representation is lossy.

## Test/build signals
Tests should cover AMD64 builds with and without AVX hardware capabilities, GDB `info registers`, register writes to GPRs and `rip`, inferior calls that adjust `rsp`, shadow-register XML mode, and TLS lookup through `%fs`-based DTV access.
