# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/rbit.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/rbit.s`
Positive test for predicated vector `rbit`; it covers `.b/.h/.s/.d` encodings, feature gating, unknown decode, and explicit `movprfx` compatibility sequences. It integrates with both instruction encoding and post-`movprfx` safety rules; study note: unlike diagnostics files for some ops, here the positive file only checks legal `movprfx` pairings.
