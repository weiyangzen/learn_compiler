# Research: sources/llvm-project/llvm/test/MC/RISCV/rv32zbb-aliases-valid.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv32zbb-aliases-valid.s`
Alias validation for `ror` under `+zbb`, confirming it canonicalizes to `rori` for immediate form in both assembly and objdump. This is a narrow alias-mapping regression.
