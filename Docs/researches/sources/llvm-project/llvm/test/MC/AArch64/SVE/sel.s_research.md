# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/sel.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sel.s`
Positive `sel` test; it shows that some `sel` forms canonicalize to `mov` in disassembly when both data sources are the same, while other forms print as `sel`. It is important for aliasing behavior, encoding stability across predicate/vector forms, and feature gating; study note: this file is more about pretty-print canonicalization than raw mnemonic preservation.
