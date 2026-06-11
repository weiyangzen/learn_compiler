# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/lasta-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/lasta-diagnostics.s`
Purpose: negative coverage for `lasta`, which extracts the last active element under a predicate. Important checks enforce restricted predicate `p0..p7`, scalar/vector destination element-width compatibility, and MOVPRFX incompatibility. Integration role: validates one of the predicate-driven horizontal-extract instructions. Risks/study notes: this file documents both GPR and SIMD-scalar destination forms.
