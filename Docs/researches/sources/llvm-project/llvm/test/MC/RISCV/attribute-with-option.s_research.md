# Research: sources/llvm-project/llvm/test/MC/RISCV/attribute-with-option.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/attribute-with-option.s`
Purpose: ensures file-level `.attribute arch` overrides conflicting command-line `-mattr` choices for actual assembly and for emitted build attributes. Important setup is `-mattr=+e` versus `.attribute arch, "rv32i2p1"` and instruction `lui x16, 1`, which would be invalid under RV32E. Integration role: precedence test between source-declared architecture and CLI features. Risk/study note: this is a policy assertion, not just a parse test.
