# Research: sources/llvm-project/llvm/test/MC/RISCV/rv32zclsd-alias-valid.c

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv32zclsd-alias-valid.c`
Despite the `.c` suffix, this is assembly-style alias-expansion coverage for `zclsd` compressed load/store pair syntax with omitted zero offsets and raw register spellings. It confirms canonical `c.ld/c.sd/c.ldsp/c.sdsp` printing; the odd extension is the filename, which is the main maintenance risk.
