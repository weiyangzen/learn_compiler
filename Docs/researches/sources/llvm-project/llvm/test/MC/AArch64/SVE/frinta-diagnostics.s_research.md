# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/frinta-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/frinta-diagnostics.s`
Purpose: negative parser checks for predicated `frinta`. Important checks: `.b` invalid, `/z` variant gated behind `sme2p2 or sve2p2`, and predicate limited to `p0..p7`. Integration role: protects newer-ISA gating and predicate validation for rounding instructions. Risks/study notes: the same pattern repeats across the `frint*` family.
