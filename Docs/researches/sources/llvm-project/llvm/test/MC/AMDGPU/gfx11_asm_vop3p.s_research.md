# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop3p.s

Source group: `group-006792-819124932f22`
Grouped report: `Docs/researches/groups/group-006792-819124932f22_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop3p.s`
Purpose: exhaustive positive MC encoding coverage for GFX11 VOP3P-family instructions. The file drives `llvm-mc -triple=amdgcn -mcpu=gfx1100 -show-encoding` and checks printed asm plus exact byte encodings with `FileCheck`.

Important symbols/configuration: it covers many opcode families in one place: `v_dot2_f32_{bf16,f16}`, `v_dot4_{i32_iu8,u32_u8}`, `v_dot8_{i32_iu4,u32_u4}`, `v_fma_mix_{f32,hi_f16,lo_f16}`, and a broad set of packed ops such as `v_pk_add_*`, `v_pk_fma_f16`, `v_pk_mad_*`, `v_pk_{min,max,mul,sub}*`, shifts, and arithmetic shift. Operand-space coverage is the main point: SGPR/VGPR/special registers (`vcc_lo/hi`, `exec_lo/hi`, `m0`, `src_scc`, `ttmp15`, `null`), inline literals (`0.5`, `-1`), and full 32-bit literals requiring extra encoding dwords. Modifier coverage includes `op_sel`, `op_sel_hi`, `neg_lo`, `neg_hi`, `clamp`, abs/neg forms, and mixed-lane source selection.

Dependencies: `llvm-mc`, AMDGPU GFX11 backend parsing/printing/encoding tables, `FileCheck`, and the generated check style from `utils/update_mc_test_checks.py`. The test implicitly depends on canonical printer behavior because checks match normalized asm text, not just bytes.

Integration role: this is a regression net for assembler syntax and encoder bit layout of VOP3P opcodes on GFX11. It verifies both 8-byte and 12-byte encodings, canonical spelling of operands/modifiers, and acceptance of special-register operands across opcode families.

Risks: very broad generated tests are brittle to intentional printer formatting changes; failures may reflect text canonicalization rather than broken encoding. Because cases are hand-picked rather than algorithmic, some corner combinations may still be absent. Large literal-heavy coverage also makes diffs noisy when operand classification changes.

Study notes: read this as an encoding matrix more than as algorithmic code. The repeated opcode blocks make it easy to compare which modifiers are legal across families, and the presence or absence of extra trailing dwords shows when the assembler must materialize literal operands.
