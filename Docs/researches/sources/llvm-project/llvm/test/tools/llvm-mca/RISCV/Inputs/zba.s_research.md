# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/zba.s

Source group: `group-007075-d52d72dc088d`
Grouped report: `Docs/researches/groups/group-007075-d52d72dc088d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/zba.s`
- Purpose: input list for scalar `Zba` address-generation/shift-add instructions.
- Important symbols/configuration: covers `add.uw`, `slli.uw`, `sh{1,2,3}add.uw`, and plain `sh{1,2,3}add`, all using `a0`.
- Dependencies: requires `Zba` extension support in the consuming test.
- Integration role: acts as a fixture for llvm-mca or parser tests that want a representative `Zba` opcode set without embedded assertions.
- Risks: purely syntactic corpus; no timing/resource expectations and no variation in registers/immediates.
- Study notes: this file is a good quick inventory of the scalar `Zba` opcodes llvm-mca is expected to recognize.
