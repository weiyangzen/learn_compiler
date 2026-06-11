# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrdmlah-diagnostics.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrdmlah-diagnostics.s`
Negative `sqrdmlah` coverage for indexed register restrictions, lane bounds across `.h/.s/.d`, and predicated `movprfx` incompatibility. It does not spend effort on width mismatches, so its main job is lane/register validation for both full-vector and indexed forms.
