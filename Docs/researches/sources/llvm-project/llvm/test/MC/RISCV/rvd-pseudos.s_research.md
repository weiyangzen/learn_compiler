# Research: sources/llvm-project/llvm/test/MC/RISCV/rvd-pseudos.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvd-pseudos.s`
Pseudo-expansion test for PC-relative `fld`/`fsd symbol, scratch` syntax. It shows the exact `auipc + fld/fsd %pcrel_lo(label)` sequence the assembler emits, which is ABI-relevant relocation behavior rather than instruction encoding.
