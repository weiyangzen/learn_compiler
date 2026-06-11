# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/uadalp-diagnostics.s

Source group: `group-006739-593e5c7acae2`
Grouped report: `Docs/researches/groups/group-006739-593e5c7acae2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uadalp-diagnostics.s`
Purpose: diagnostics for predicated pairwise unsigned add-accumulate-long `uadalp`. It rejects same-width instead of widening source/destination pairs, enforces restricted predicates, and checks the special rule that predicated `movprfx` with a different element size is unpredictable.
