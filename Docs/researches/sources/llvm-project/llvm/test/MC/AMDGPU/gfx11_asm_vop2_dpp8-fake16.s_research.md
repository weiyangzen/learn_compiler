# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop2_dpp8-fake16.s

Source group: `group-006775-69f70d96afa7`
Grouped report: `Docs/researches/groups/group-006775-69f70d96afa7_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop2_dpp8-fake16.s`
Purpose: validates DPP8 encodings when `-real-true16` is active, especially “fake16” behavior where half operations use whole-register operands instead of `.l`/`.h` lane selectors.
Important configuration: runs `llvm-mc` for `gfx1100` under both wavefront sizes with `-real-true16`; checks both emitted encodings and expected mode-rejection errors.
Important symbols/patterns: DPP8 syntax uses `dpp8:[...]`; `fi:1` flips the first encoding byte (`0xe9` -> `0xea`), and coverage spans the same major VOP2 families as the DPP16 tests but in a reduced matrix.
Dependencies: depends on assembler support for fake16 operand forms, `FileCheck` prefix split by wavefront mode, and canonical pretty-printing back to `*_dpp`.
Integration role: complements the true16 tests by proving the assembler’s alternate operand model and mode restrictions still produce stable encodings for DPP8.
Risks/study notes: packed-half instructions print as plain `v_add_f16 v127, v127, v127` rather than `.l`/`.h` forms here; the same `vcc` versus `vcc_lo` wavefront gating remains central, and alias canonicalization is again explicitly tested.
