# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64a-aliases-valid.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64a-aliases-valid.s`
Alias-style test for RV64 atomic instructions using explicit `0(reg)` syntax, including `lr.d`, `sc.d`, and all major `amo*.d` variants with memory-ordering suffixes. It documents a custom parser behavior that normalizes `0(reg)` to `(reg)`.
