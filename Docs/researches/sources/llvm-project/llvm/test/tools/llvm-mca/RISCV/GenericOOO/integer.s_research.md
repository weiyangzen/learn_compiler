# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/GenericOOO/integer.s

Source group: `group-007073-4e1bb451ef37`
Grouped report: `Docs/researches/groups/group-007073-4e1bb451ef37_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/GenericOOO/integer.s`
- Purpose: generic-ooo coverage for scalar integer scheduling, including base integer ops, branches/jumps, loads/stores, multiply/divide, CSR accesses, Zicond, and several bitmanip subsets.
- Important configuration: `# RUN` uses `-mattr=+rva23u64,+zbc,+zbkb,+zbkx -mcpu=generic-ooo`; the file covers `I`, `M`, `Zicsr`, duplicated `Zicond`, `Zba`, `Zbb`, `Zbc`, `Zbs`, `Zbkb`, and `Zbkx`, while cache-block ops are commented out.
- Dependencies and integration: depends on generic-ooo branch/int/LSU/muldiv resources plus assembler canonicalization; CHECK output rewrites some encodings to aliases or symbolic forms such as `sltiu ... 1` -> `seqz`, CSR numbers -> names, and branch labels -> `.LtmpN`.
- Risks and study notes: simple ALU/bitmanip ops are uniformly cheap, loads/stores use LSU, and divide/remainder dominate `GenericOOOMulDiv` pressure. The duplicate Zicond block means this file is also implicitly checking repeatability, but it increases maintenance noise.
