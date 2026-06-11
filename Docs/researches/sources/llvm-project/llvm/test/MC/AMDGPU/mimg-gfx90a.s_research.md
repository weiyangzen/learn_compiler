# Research: sources/llvm-project/llvm/test/MC/AMDGPU/mimg-gfx90a.s

Source group: `group-006898-72837bbb2f27`
Grouped report: `Docs/researches/groups/group-006898-72837bbb2f27_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/mimg-gfx90a.s`
- Purpose: positive encoding test for MIMG instructions newly supported on `gfx90a`.
- Important configuration: `llvm-mc -mcpu=gfx90a -show-encoding` must accept each instruction and print exact 8-byte encodings.
- Important symbols/coverage: image atomics, `image_get_resinfo`, `image_load/store`, mip/pck/sgn variants, and `image_sample`; modifiers include `dmask`, `unorm`, `glc`, `lwe`, `a16`.
- Dependencies/integration: complements the negative `mimg-err*.s` files by proving feature enablement and encoder bit layouts for gfx90a MIMG forms.
- Risks/study notes: the file is concise but strategically chosen: it covers one representative encoding per mnemonic family, which is enough to catch opcode-map regressions without reproducing the full combinatorial matrix from `mimg.s`.
