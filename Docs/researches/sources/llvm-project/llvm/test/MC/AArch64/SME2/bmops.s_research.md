# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/bmops.s

Source group: `group-006716-f59079acc70d`
Grouped report: `Docs/researches/groups/group-006716-f59079acc70d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bmops.s`
Positive encoding tests for `bmops` under `+sme2`. The structure mirrors `bmopa.s`, verifying the subtract opcode encoding while keeping tile/predicate/source operand classes identical. Dependencies are the standard LLVM MC/FileCheck pipeline with feature gating and unknown decode checks. Study note: this is another paired-opcode file where byte deltas, not operand grammar, are the primary thing being locked.
