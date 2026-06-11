# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmaxnm-diagnostics.s

Source group: `group-006715-88f45f5605ff`
Grouped report: `Docs/researches/groups/group-006715-88f45f5605ff_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmaxnm-diagnostics.s`
Negative diagnostics for `bfmaxnm`, structurally mirroring `bfmax-diagnostics.s` for tuple legality, restricted scalar registers, and suffix matching. Study note: this shows the parser shape is shared with `bfmax`, so the file mainly protects mnemonic-specific routing and exact message stability.
