# Research: sources/llvm-project/llvm/test/MC/RISCV/compress-cjal.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/compress-cjal.s`
Purpose: tests RV32-only compression of `jal ra, imm` into `c.jal`. Important configuration is `-mattr=+c` on `riscv32`; checks compare alias and no-alias assembly/disassembly forms plus encoding bytes. Integration role: compressed aliasing and opcode selection coverage. Risk/study note: the RV32-only restriction is the key semantic point.
