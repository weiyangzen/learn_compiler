# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_global_load_tr.s

Source group: `group-006813-6a24d0982314`
Grouped report: `Docs/researches/groups/group-006813-6a24d0982314_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_global_load_tr.s`
- Purpose: mode-sensitive test for `global_load_tr_*` instructions under `wavefrontsize32` vs `wavefrontsize64`.
- Important symbols/config: four RUN lines split positive encodings and negative diagnostics for W32/W64; operand shapes differ by mode (`v[1:4]` vs `v[1:2]`, scalar vs vector address forms, signed offsets).
- Dependencies/integration: depends on subtarget mode attributes (`-mattr=+wavefrontsize32/+wavefrontsize64`) and assembler operand validation keyed to mode.
- Risks: easy place for mode gating bugs; same mnemonic accepts different destination register widths depending on wavefront size, so tuple-size validation must stay synchronized with ISA rules.
- Study notes: use this file to understand that `global_load_tr_b128`/`b64` are not just feature-gated, but shape-gated by wavefront mode.
