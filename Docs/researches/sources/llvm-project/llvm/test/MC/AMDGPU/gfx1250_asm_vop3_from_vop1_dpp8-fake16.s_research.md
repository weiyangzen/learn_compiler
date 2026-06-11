# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vop3_from_vop1_dpp8-fake16.s

Source group: `group-006810-19d6955307c4`
Grouped report: `Docs/researches/groups/group-006810-19d6955307c4_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vop3_from_vop1_dpp8-fake16.s`
- Purpose: same general opcode family as above, but in `-real-true16` mode and specifically for DPP8 forms using “fake16” operand spelling where half-precision-style ops are written without explicit `.l/.h` lane suffixes.
- Important configuration: `llvm-mc ... -mcpu=gfx1250 -mattr=-real-true16 -show-encoding`; negative coverage again asserts the instructions are unsupported on `gfx1200`.
- Important symbols/features: `dpp8:[...]` swizzles are the core operand under test. The file checks the same modifier space that matters for these forms: `mul`, `div`, `fi`, `clamp`, `byte_sel`, and canonicalized `op_sel:[1,0]` for packed conversions. Covered opcodes include `v_tanh_*`, `v_prng_b32`, multiple BF16 math ops, `v_cvt_f16_bf8`, `v_cvt_f16_fp8`, `v_cvt_f32_fp8`, `v_cvt_pk_f16_*`, and `v_sat_pk4_*`.
- Dependencies/integration role: exercises the assembler’s operand-mode sensitivity under `-real-true16`, especially canonical printing differences between fake16 and real true16 spellings.
- Risks: because it shares opcode coverage with the real-true16 DPP8 test, duplication may obscure gaps; the value here is mostly operand spelling and canonicalization, not new opcode breadth.
- Study notes: compare this file directly with the real-true16 DPP8 variant to see which operands collapse from `.l/.h` forms to whole-register forms and where the assembler still prints normalized `op_sel`.
