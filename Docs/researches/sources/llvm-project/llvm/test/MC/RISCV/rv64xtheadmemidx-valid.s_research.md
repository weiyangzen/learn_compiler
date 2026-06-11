# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64xtheadmemidx-valid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64xtheadmemidx-valid.s`
Broad positive coverage for T-Head indexed integer memory ops: post-indexed byte/half/word/dword loads/stores and register-indexed signed/unsigned load/store variants, including unsigned “ur” forms. It exercises exact encodings across multiple element sizes and modes; main risk is no semantic relation checks between mnemonic families beyond encoding tables.
