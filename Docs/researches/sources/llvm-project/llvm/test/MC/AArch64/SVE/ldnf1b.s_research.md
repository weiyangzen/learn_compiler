# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnf1b.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnf1b.s`
Positive SVE-only coverage for `ldnf1b`. The test enumerates `.b/.h/.s/.d` destinations, base `[x0]`, and `mul vl` offsets for each width, making it the main legal-surface reference for non-fault byte loads.
