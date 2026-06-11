# Research: sources/llvm-project/llvm/test/MC/AMDGPU/trap.s

Source group: `group-006900-d99ef589ccc9`
Grouped report: `Docs/researches/groups/group-006900-d99ef589ccc9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/trap.s`
- Purpose: Verifies trap-handler register names (`ttmp*`, `tma_*`, `tba`, etc.), their encodings, and generation-specific availability.
- Important symbols/config: Covers scalar/vector ops using trap temporaries, wider trap-register tuples, SMRD loads into trap register blocks, and GFX9-only `ttmp12..15`.
- Dependencies: Register-name tables, aliasing rules for trap-related special registers, and generation-dependent register-file layouts.
- Integration role: Critical ABI/tooling test for trap handler assembly, where named special registers must map to exact physical encodings.
- Risks: Trap register numbering changed on `GFX9`; availability of `tma/tba` and large `ttmp` ranges is heavily target-dependent and easy to misencode.
- Study notes: This file is a strong reference for special-register ABI deltas between `SICI/VI` and `GFX9`.
