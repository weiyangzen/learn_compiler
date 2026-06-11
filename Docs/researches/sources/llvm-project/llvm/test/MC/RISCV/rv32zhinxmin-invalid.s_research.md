# Research: sources/llvm-project/llvm/test/MC/RISCV/rv32zhinxmin-invalid.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv32zhinxmin-invalid.s`
Negative `zhinxmin` test proving classic FP syntax is still rejected, some `Zfh/Zfhmin` conversions require the FP extension family, and `fmadd.h` remains a `Zhinx`-only capability. It documents the smaller feature envelope of `Zhinxmin`.
