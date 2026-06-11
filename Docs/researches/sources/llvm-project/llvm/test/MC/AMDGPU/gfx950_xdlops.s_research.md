# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx950_xdlops.s

Source group: `group-006887-718ff2702680`
Grouped report: `Docs/researches/groups/group-006887-718ff2702680_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx950_xdlops.s`
- Purpose: tests `v_dot2c_f32_bf16` encodings on `gfx950` across E32, E64, and DPP forms.
- Important symbols/configuration: covers DPP controls (`quad_perm`, `row_*`, `wave_*`, masks, `bound_ctrl`), source modifiers on either operand, literal/immediate canonicalization (`10.1` printed as `0x4122`), and E64 modifiers like `clamp div:2` / `mul:4`.
- Dependencies/integration: exercises XDLOPs instruction parsing plus DPP encoding paths and the general source-modifier machinery for mixed scalar/vector/system operands.
- Risks/study notes: broad operand diversity makes this a good “surface area” test; if DPP bit packing, literal canonicalization, or special-register numbering shifts, many unrelated-looking lines can fail together.
