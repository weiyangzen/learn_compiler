# Research: sources/llvm-project/llvm/test/MC/Hexagon/instructions/xtype_alu.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/instructions/xtype_alu.s`
MC round-trip test for Hexagon XTYPE/ALU encodings, covering scalar, doubleword, halfword, vector, saturating, rounding, and accumulate forms. Important structure is the `# RUN: llvm-mc ... | llvm-objdump ... | FileCheck` pipeline plus byte-accurate `# CHECK` lines keyed to PRM 11.10.1 mnemonics like `add`, `abs`, `round`, `vavg*`, `vmax*`, `vsub*`; it depends on Hexagon assembler/disassembler support and integrates as broad opcode regression coverage. Main risk is brittle maintenance and silent gaps despite breadth; study it by grouping suffix semantics such as `:sat`, `:rnd`, `:crnd`, `:raw:hi/lo`, and scalar vs vector families.
