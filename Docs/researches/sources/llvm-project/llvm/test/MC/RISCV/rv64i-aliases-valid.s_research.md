# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64i-aliases-valid.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64i-aliases-valid.s`
Large positive RV64 alias-expansion suite for 64-bit literal materialization, `la/lla`, relocation-bearing `li`, `negw/sext.w`, and zero-offset load/store aliases. It is a key executable reference for how LLVM synthesizes 64-bit constants and when it prefers `addiw` vs `addi`.
