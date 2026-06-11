# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/adclb.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/adclb.s`
Positive encode/decode test for `adclb` with `.s` and `.d` forms, assembled under `+sve2` or `+sme`. Integration role is SVE2 arithmetic coverage plus proof that unpredicated `movprfx` can precede it safely.
