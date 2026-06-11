# Research: sources/llvm-project/llvm/test/MC/AMDGPU/vinterp.s

Source group: `group-006900-d99ef589ccc9`
Grouped report: `Docs/researches/groups/group-006900-d99ef589ccc9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/vinterp.s`
- Purpose: Positive encoding tests for GFX11+ interpolation instructions with `+real-true16`.
- Important symbols/config: Extends f32 interpolation with true16 lane selectors like `v1.l`, `v1.h`, result halves `v0.l/h`, `clamp`, signs, and `wait_exp`.
- Dependencies: Real-true16 operand parser, GFX11+/GFX12 encoding tables.
- Integration role: Documents exact register-lane semantics and encoding of true16 interpolation instructions.
- Risks: Lane-selector bits (`.l/.h`) are easy to mispack; same mnemonics in fake16 mode print similarly but mean different operand encodings.
- Study notes: The key delta from `vinterp-fake16.s` is explicit half-lane addressing in both source and destination operands.
