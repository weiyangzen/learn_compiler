# Research: sources/llvm-project/llvm/test/MC/RISCV/rv32zaamo-invalid.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv32zaamo-invalid.s`
Negative atomic-memory-op test for RV32 `A`/`Zaamo`, focused on required parenthesized address syntax, zero-only optional offset, and legal suffixes `.aq/.rl/.aqrl`. It ties assembler parsing to atomic mnemonic spelling rules.
