# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/bfcvt-diagnostics.s

Source group: `group-006715-88f45f5605ff`
Grouped report: `Docs/researches/groups/group-006715-88f45f5605ff_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfcvt-diagnostics.s`
Negative tests for `bfcvt`, verifying that the source must be a 2-register `.s` list starting on the required alignment and the destination must be `.h`. The file’s value is in pinning exact diagnostic behavior for bad list sizes and suffix mismatches; risk is limited coverage outside those parser checks.
