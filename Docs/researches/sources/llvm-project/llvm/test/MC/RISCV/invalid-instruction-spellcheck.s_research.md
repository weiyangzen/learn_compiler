# Research: sources/llvm-project/llvm/test/MC/RISCV/invalid-instruction-spellcheck.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/invalid-instruction-spellcheck.s`
Regression coverage for mnemonic spellcheck suggestions under different triples and feature sets. The key dependency is LLVM’s feature-filtered suggestion engine: the same typo should produce different candidate sets on rv32 vs rv64 and with or without `+f`; the risk is mostly ordering/content drift as the mnemonic table evolves.
