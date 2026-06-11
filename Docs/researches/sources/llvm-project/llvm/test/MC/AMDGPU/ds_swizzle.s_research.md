# Research: sources/llvm-project/llvm/test/MC/AMDGPU/ds_swizzle.s

Source group: `group-006755-35947b204b81`
Grouped report: `Docs/researches/groups/group-006755-35947b204b81_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/ds_swizzle.s`
Purpose: tests newer DS swizzle modes `FFT` and `ROTATE`, with generation gating and error handling. Important configuration separates pre-GFX9, GFX9, and GFX10+ behavior, and also checks raw numeric offsets (`0xf000`, `0xd000`) against their swizzle aliases. Dependencies are the swizzle macro parser, target feature bits, and packed immediate encoding rules for these newer modes. Integration role: guarantees that newer symbolic swizzle forms are accepted only where architecturally valid and canonicalize to the expected raw encodings. Risks/study notes: raw immediates overlapping semantic modes make this file useful for studying backward-compatibility and canonical printing.
