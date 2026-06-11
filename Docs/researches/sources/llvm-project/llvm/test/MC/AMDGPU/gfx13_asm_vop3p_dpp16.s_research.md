# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vop3p_dpp16.s

Source group: `group-006872-336de4ab2a5d`
Grouped report: `Docs/researches/groups/group-006872-336de4ab2a5d_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vop3p_dpp16.s`
- Purpose: focused MC test for GFX13 VOP3P instructions with DPP16 modifiers, specifically on `v_fma_mix_*` forms lowered/printed as `_e64_dpp`.
- Important configuration: same `llvm-mc`/`FileCheck`/round-trip structure as the main file, but restricted to DPP-enabled cases on `gfx1310`.
- Important symbols: `v_fma_mix_f32`, `v_fma_mix_f32_bf16`, `v_fma_mixhi_bf16`, `v_fma_mixhi_f16`, `v_fma_mixlo_bf16`.
- Important DPP controls covered: `row_ror`, `quad_perm`, `row_mask`, `bank_mask`, `bound_ctrl`, and `clamp`; the checked output shows canonical `_e64_dpp` spellings and defaulted fields such as `row_mask:0xf` or `bank_mask:0xf` when implied.
- Dependencies: AMDGPU DPP encoding support in the MC layer and the disassembler’s pretty-printer.
- Integration role: isolates DPP16 encoding/printing from the much larger generic VOP3P matrix, making regressions in lane-permute operand packing easier to pinpoint.
- Risks: narrow instruction coverage; only a few opcodes are exercised, so DPP16 bugs could still hide in other VOP3P instructions or in invalid-combination diagnostics.
- Study notes: this file is mainly about modifier-field packing, not opcode breadth. The canonical disassembly text is important here because it materializes implicit masks and rewrites the mnemonic to `_e64_dpp`.
