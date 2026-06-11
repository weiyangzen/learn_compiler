# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop2_t16_promote.s

Source group: `group-006826-c28dbb0037c8`
Grouped report: `Docs/researches/groups/group-006826-c28dbb0037c8_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop2_t16_promote.s`
- Purpose: verifies promotion of true16 `.h`/`.l` operand patterns to `e64` / `e64_dpp` encodings, including correct `op_sel` emission.
- Important configuration: `gfx1200`, `+real-true16`, `-show-encoding`, and `--implicit-check-not=_e32` to force widened canonical output.
- Important symbols/forms: upper-half operands print explicit `op_sel:[1,1,1]` or `op_sel:[1,1,1,1]` on `v_fmac_f16`; both `dpp8` and `quad_perm` promoted encodings are checked.
- Dependencies: true16 subregister parsing, `op_sel` synthesis, promotion logic, and DPP encoder paths.
- Integration role: validates the assembler’s rewrite from half-register source syntax into fully widened encodings for add/ldexp/max/min/mul/sub/subrev/fmac.
- Risks and study notes: this file is the true16 counterpart to fake16 promotion tests; if `op_sel` packing, mnemonic printing, or DPP-e64 formatting changes, it will fail even when base opcode selection still works.
