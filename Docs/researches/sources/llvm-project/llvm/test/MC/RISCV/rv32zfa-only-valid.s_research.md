# Research: sources/llvm-project/llvm/test/MC/RISCV/rv32zfa-only-valid.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv32zfa-only-valid.s`
Positive RV32 `Zfa` test for `fmvh.x.d` and `fmvp.d.x`, requiring `+zfa,+d,+zfh` and checking missing-`Zfa` diagnostics. It is narrow but important because these are additional-FP instructions layered on top of other FP extensions.
