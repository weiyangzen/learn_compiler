# Research: sources/valgrind/coregrind/m_gdbserver/valgrind-low-mips64.c

## Purpose
`valgrind-low-mips64.c` is the MIPS64 low-level adapter for Valgrind gdbserver. It exposes 64-bit MIPS registers to GDB, maps them to `VexGuestMIPS64State`, and carries over MIPS branch-delay breakpoint handling.

## Important APIs/data structures
- `regs[]` defines 64-bit `r0` through `r31`, `status`, `lo`, `hi`, `badvaddr`, `cause`, `pc`, 64-bit `f0` through `f31`, `fcsr`, `fir`, and `restart`.
- `expedite_regs[]` prioritizes `r29` and `pc`.
- `getUInt`, `mips_instruction_has_delay_slot`, and `mips_adjust_breakpoint_address` support delay-slot breakpoint correction.
- `transfer_register` maps GDB register order to `VexGuestMIPS64State`.
- `target_xml` selects MIPS64 XML descriptions, including shadow-register variants.
- `target_get_dtv` provides the MIPS64 DTV pointer hook.

## Control flow
`mips64_init_architecture` installs `low_target`. Fetching or storing registers goes through the same absolute-register split used by other low files. PC transfer adjusts `guest_PC` when a stop appears to be associated with a branch delay slot, so GDB sees the branch instruction rather than a confusing delay-slot PC.

## Dependencies
The file depends on shared gdbserver headers, register cache definitions, `valgrind_low.h`, Valgrind thread state, VEX MIPS64 guest layout, platform endianness macros, and debuginfo for function-boundary checks.

## Integration points
`target.c` selects this adapter under `VGA_mips64`. Its XML names and register table must match GDB target descriptions, and TLS support integrates with the generic TLS resolver in `target.c`.

## Risks
The branch-delay logic shares the same instruction decoding risks as MIPS32. Some architectural status/trap/restart registers are not backed by VEX fields. Since all registers are 64-bit in the table, size mismatches against XML or GDB expectations would affect complete register packets.

## Test/build signals
Validation should cover MIPS64 endian variants, GDB register packet round trips, breakpoints in and around branch delay slots, floating-point register access, shadow-register mode, and TLS variable lookup.
