# Research: sources/llvm-project/llvm/test/MC/RISCV/Relocations/expr-err.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/Relocations/expr-err.s`
Purpose: negative test for invalid non-relocatable expressions inside RISC-V relocation operators. Important symbol is `tls`, mixed with `.Ltmp1` in subtraction expressions; operators covered include `%hi`, `%lo`, `%tprel_*`, `%tls_*_pcrel_hi`, `%pcrel_hi`, `%got_pcrel_hi`, and `%pcrel_lo`. Integration role: assembler expression validator coverage. Risk/study note: every failure is “expected relocatable expression,” but each operator has its own acceptance rules underneath.
