# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/rdffr.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/rdffr.s`
Positive test for `rdffr`; it covers unpredicated and predicated `.b` forms, but notably requires `sve` only, not `sve or sme`, so the `+sme` run is expected to fail. This file is important for feature-gate separation between base SVE and SME; study note: it also distinguishes two opcode forms (`p0.b` vs `p0.b, p0/z`).
