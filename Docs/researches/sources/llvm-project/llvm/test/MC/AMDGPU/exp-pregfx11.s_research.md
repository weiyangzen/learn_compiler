# Research: sources/llvm-project/llvm/test/MC/AMDGPU/exp-pregfx11.s

Source group: `group-006755-35947b204b81`
Grouped report: `Docs/researches/groups/group-006755-35947b204b81_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/exp-pregfx11.s`
Purpose: positive encoding/canonical-printing test for pre-GFX11 export syntax, including optional comma after the target and legacy targets like `null` and `param31`. Important configuration compares SI, GFX8/9, and GFX10 encodings while keeping semantics aligned. Dependencies are export parser normalization and generation-dependent encoding backends. Integration role: ensures older textual forms continue to parse and print consistently while GFX10 still uses `exp` naming. Risks/study notes: this file is especially about syntax normalization; multiple source spellings must canonicalize identically.
