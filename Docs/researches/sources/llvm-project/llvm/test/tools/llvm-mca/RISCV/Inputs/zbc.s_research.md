# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/zbc.s

Source group: `group-007075-d52d72dc088d`
Grouped report: `Docs/researches/groups/group-007075-d52d72dc088d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/zbc.s`
- Purpose: tiny input file for scalar `Zbc` carry-less multiply instructions.
- Important symbols/configuration: includes exactly `clmul`, `clmulr`, and `clmulh`.
- Dependencies: requires `Zbc` support.
- Integration role: fixture-level opcode presence test for llvm-mca/assembler consumers.
- Risks: too small to catch operand-shape or scheduling corner cases; it only proves the three mnemonics parse in this operand form.
- Study notes: useful as the scalar analogue of the vector `Zvbc` input file.
