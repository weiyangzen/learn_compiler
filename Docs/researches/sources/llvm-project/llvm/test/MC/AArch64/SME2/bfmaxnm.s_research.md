# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmaxnm.s

Source group: `group-006715-88f45f5605ff`
Grouped report: `Docs/researches/groups/group-006715-88f45f5605ff_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmaxnm.s`
Positive tests for `bfmaxnm`, using the same harness and operand families as `bfmax.s` but different opcode selector bits in the checked encodings. Its role is to ensure encoding/printing stays distinct from `bfmax`; risk is mostly duplication-driven maintenance drift.
