# Research: sources/llvm-project/llvm/test/MC/AMDGPU/dpp-err.s

Source group: `group-006755-35947b204b81`
Grouped report: `Docs/researches/groups/group-006755-35947b204b81_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/dpp-err.s`
Purpose: cross-generation negative/positive test for DPP operand families that changed meaning between GFX8/9 and GFX10. It checks that `row_share`/`row_xmask` are accepted only on GFX10, while older wave/row broadcast forms are rejected there but accepted on `tonga/gfx900`. Dependencies are GPU-specific DPP parser tables and FileCheck prefixes split by architecture families. Integration role: prevents accidental widening or narrowing of accepted DPP mnemonics across generations. Risks/study notes: this is primarily a feature-matrix test, not an encoding-depth test.
