# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/index-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/index-diagnostics.s`
Purpose: negative coverage for `index` immediate/scalar combinations. Important checks enforce immediate range `[-16,15]`, reject invalid scalar register width combinations (`x` vs `w` depending on vector width), and mark both predicated/unpredicated MOVPRFX followed by `index` as unpredictable. Integration role: validates the many operand-form permutations of sequence generation. Risks/study notes: error text for invalid register combinations reuses the immediate-range wording, which is worth noting when reading failures.
