# Research: sources/llvm-project/llvm/test/MC/BPF/bad-tied.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/BPF/bad-tied.s`
Negative BPF tests for instructions requiring tied dst/source registers, like `bswap*`, `atomic_fetch_*`, and `xchg`. It ensures parser/validator enforces operand aliasing constraints.
