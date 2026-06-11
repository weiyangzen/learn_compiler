# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/bfcvtnt-diagnostics.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/bfcvtnt-diagnostics.s`
Negative BF16 validator for `bfcvtnt`, checking width legality, rejection of `/z` without newer architecture levels, restricted predicate range, and movprfx unpredictability. Compared with `bfcvt-diagnostics.s`, it shows this variant is stricter about prefix interaction.
