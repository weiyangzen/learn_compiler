# Research: sources/llvm-project/llvm/test/MC/Hexagon/out_of_range.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/out_of_range.s`
Collects out-of-range immediate diagnostics for a 64-bit constant form and byte-compare immediates. Important failures are a `##` constant with low-part overflow and `cmpb.eq` using `-257` / `256`; it integrates as range-check coverage across different operand classes. Risk is message-format coupling, especially hex/decimal dual rendering.
