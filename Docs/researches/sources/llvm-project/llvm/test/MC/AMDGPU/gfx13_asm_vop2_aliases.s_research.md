# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vop2_aliases.s

Source group: `group-006862-b4e94c56ac12`
Grouped report: `Docs/researches/groups/group-006862-b4e94c56ac12_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vop2_aliases.s`
This is a focused alias test ensuring older or shorter mnemonic spellings assemble to the canonical GFX13 VOP2 mnemonics and encodings. It uses only `wavefrontsize32`, likely because alias resolution itself is the target rather than wavefront legality.

Important symbols/configuration:
- `RUN: llvm-mc ... -mattr=+real-true16,+wavefrontsize32 -show-encoding`.
- Checks show alias normalization:
  - `v_min_f32` -> `v_min_num_f32_e32`
  - `v_max_f32` -> `v_max_num_f32_e32`
  - `v_min_f16` -> `v_min_num_f16_e32`
  - `v_max_f16` -> `v_max_num_f16_e32`
  - `v_max_f64` / `v_min_f64` -> corresponding `_num_` forms

Integration role:
- Protects the asm parser/printer alias tables so user-facing mnemonics continue to map to the canonical instruction names used by LLVM MC output and encoding logic.

Risks and study notes:
- Small file, but important compatibility coverage: if alias tables or canonical printer names change, front-end acceptance may still work while emitted text changes unexpectedly.
- It complements `gfx13_asm_vop2.s` by separating alias expectations from the much larger base encoding matrix.
