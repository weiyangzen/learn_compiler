# Research: sources/valgrind/coregrind/m_gdbserver/valgrind-low-mips32.c

## Purpose
`valgrind-low-mips32.c` implements the MIPS32 low-level GDB target adapter. It maps MIPS general, special, floating-point, and PC registers to `VexGuestMIPS32State` and contains MIPS-specific breakpoint adjustment for branch delay slots.

## Important APIs/data structures
- `regs[]` defines `r0` through `r31`, `status`, `lo`, `hi`, `badvaddr`, `cause`, `pc`, `f0` through `f31`, `fcsr`, `fir`, and `restart`.
- `expedite_regs[]` prioritizes `r29` and `pc`.
- `get_pc`/`set_pc` access the GDB-visible `pc`.
- `getUInt` reads instructions with `_MIPSEL` or `_MIPSEB` endianness handling.
- `mips_instruction_has_delay_slot` and `mips_adjust_breakpoint_address` move breakpoint reporting out of branch delay slots when needed.
- `transfer_register` maps register numbers to `VexGuestMIPS32State`.
- `target_get_dtv` supplies MIPS TLS DTV location.

## Control flow
Initialization installs `low_target`. Register transfers identify the shadow set and per-set register. When transferring the `pc`, the adapter first calls `mips_adjust_breakpoint_address`, which may inspect the previous instruction and debuginfo function boundary before reporting the PC to GDB.

## Dependencies
The file depends on shared gdbserver headers, `valgrind_low.h`, Valgrind thread state, VEX MIPS32 state fields, and debuginfo through the branch-delay breakpoint adjustment.

## Integration points
`target.c` selects this adapter under `VGA_mips32`. Breakpoint/watchpoint behavior integrates indirectly with `VG_(gdbserver_point)` through the PC value GDB sees after a stop. TLS support plugs into `valgrind_get_tls_addr`.

## Risks
Delay-slot adjustment reads guest instructions and relies on correct endianness and function-boundary detection. Unsupported special registers (`status`, `badvaddr`, `cause`, `restart`) are not modeled and remain no-op transfers. Any mismatch between `regs[]`, XML descriptions, and switch cases will corrupt GDB register packets.

## Test/build signals
Tests should include little- and big-endian MIPS32 builds, breakpoints on branch-delay-slot instructions, stepping around branches, GPR/FPU register display, shadow-register mode, and TLS lookup.
