# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/add.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/add.s`
Vector arithmetic encoding suite for `+v`, centered on add/widening-add/carry-add/saturating-add/averaging-add and widening-convert instructions across `vv/vx/vi/wv/wx` forms, masked and unmasked. Important symbols are exact encodings and the common no-`V` diagnostic; this file is broad enough to study encoding-field patterns, though it stays within one semantic family (`add`).
