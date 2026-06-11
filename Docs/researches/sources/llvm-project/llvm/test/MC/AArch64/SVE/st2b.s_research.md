# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/st2b.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st2b.s`
Positive encode/decode test for `st2b` with register-offset and VL-scaled base forms, under both `+sve` and `+sme`. Important visible behavior is objdump canonicalizing `{ z0.b, z1.b }`, acceptance of plain base `[x0]` and register offset `[x0, x0]`, and exact bytes for immediate `mul vl` forms; this anchors MC encoding for paired byte stores.
