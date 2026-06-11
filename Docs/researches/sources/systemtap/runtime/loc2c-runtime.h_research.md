# Research: sources/systemtap/runtime/loc2c-runtime.h

Source group: `group-007657-7e512726aee1`
Grouped report: `Docs/researches/groups/group-007657-7e512726aee1_research.md`

## `sources/systemtap/runtime/loc2c-runtime.h`
- Architecture-dependent support macros used by translator-generated DWARF/location-expression code.
- Provides generic helpers (`op_abs`, `fetch_bitfield`, `store_bitfield`, `dwarf_div_op`, `dwarf_mod_op`) and a large set of `pt_dwarf_register_*` mappings from DWARF register numbers to `struct pt_regs` fields across x86, ia64, powerpc, mips, riscv, arm64, arm, and s390.
- Fault handling is standardized through `DEREF_FAULT`, `STORE_DEREF_FAULT`, and `CATCH_DEREF_FAULT`, with optional suppression under `STP_SKIP_BADVARS`.
- Integration role: generated probe code can evaluate location expressions and fetch/store registers without embedding arch-specific logic itself.
- Risks/study notes: extremely ABI-sensitive. Some registers are read via inline asm (xmm/v registers), and many macros assume exact kernel `pt_regs` layouts and trap semantics.
