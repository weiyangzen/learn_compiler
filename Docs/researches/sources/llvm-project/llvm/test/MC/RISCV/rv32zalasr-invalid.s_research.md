# Research: sources/llvm-project/llvm/test/MC/RISCV/rv32zalasr-invalid.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv32zalasr-invalid.s`
Negative test for acquire/release load/store aliases under `zalasr`, proving RV64-only `ld/sd` forms, rejecting malformed suffix spellings, and enforcing zero optional offsets. It is mainly parser-surface coverage for mnemonic suffix conventions.
