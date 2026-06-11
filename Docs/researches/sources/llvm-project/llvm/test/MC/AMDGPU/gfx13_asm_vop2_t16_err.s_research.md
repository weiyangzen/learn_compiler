# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vop2_t16_err.s

Source group: `group-006863-fff29239ce82`
Grouped report: `Docs/researches/groups/group-006863-fff29239ce82_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vop2_t16_err.s`
- Purpose: negative coverage for true16 VOP2 forms that are not allowed to remain in compact `e32`/`dpp` encodings when certain operands use `v255`.
- Important configuration: the test runs `not llvm-mc -mcpu=gfx1310 -show-encoding` and checks only for errors. There is no explicit `-mattr=+real-true16` in the visible `RUN` line, so the file is relying on whatever true16 behavior is available under this CPU in the assembler path being tested.
- Important symbols and forms: it systematically varies `v255` across destination, source 0, and source 1 for true16 instructions such as `v_add_f16_*`, `v_fmac_f16_*`, `v_ldexp_f16_*`, `v_max_num_f16_*`, `v_min_num_f16_*`, `v_mul_f16_*`, `v_sub_f16_*`, and `v_subrev_f16_*`. The same invalid patterns are checked for plain `_e32`, `quad_perm` DPP16, and `dpp8` forms.
- Dependencies/integration role: this file is the “must reject” half of the promotion behavior validated by the next file. It ensures the assembler does not incorrectly encode these operand combinations in compact forms instead of requiring a wider encoding path.
- Risks: the diagnostics are not fully uniform here: many lines expect `operands are not valid for this GPU or mode`, while `v_max_num_f16_*` and `v_min_num_f16_*` expect `invalid operand for instruction`. That implies multiple validation paths, which can drift independently.
- Study notes: the value of this file is in the matrix structure, not single cases. Read it together with `gfx13_asm_vop2_t16_promote.s`: this file proves compact forms are rejected, while the promote file proves the generic mnemonic is widened automatically.
