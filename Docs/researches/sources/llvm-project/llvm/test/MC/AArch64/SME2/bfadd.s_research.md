# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/bfadd.s

Source group: `group-006715-88f45f5605ff`
Grouped report: `Docs/researches/groups/group-006715-88f45f5605ff_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfadd.s`
Positive encoding/disassembly tests for `bfadd` with `+sme-b16b16`, using the standard LLVM MC round-trip harness and `<unknown>` fallback when `sme2` is masked out. Visible coverage focuses on `za.h` destinations with `vgx2` and `vgx4` source lists plus canonical spellings with and without explicit `vgx*`; study note: this is a compact opcode smoke test, but the repetitive table and a few comment-format inconsistencies are maintenance risks.
