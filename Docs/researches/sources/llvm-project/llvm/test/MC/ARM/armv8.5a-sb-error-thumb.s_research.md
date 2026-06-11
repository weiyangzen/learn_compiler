# Research: sources/llvm-project/llvm/test/MC/ARM/armv8.5a-sb-error-thumb.s

Source group: `group-006903-a84790245c15`
Grouped report: `Docs/researches/groups/group-006903-a84790245c15_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/armv8.5a-sb-error-thumb.s`
Purpose: verifies `sb` is not predicable in Thumb IT blocks. Important config: `it eq` followed by `sbeq`; integration role: predication legality diagnostics, not encoding; study note: the exact message distinguishes “condition code specified” from generic invalid instruction errors.
