# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vop3_from_vop1_dpp16.s

Source group: `group-006810-19d6955307c4`
Grouped report: `Docs/researches/groups/group-006810-19d6955307c4_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vop3_from_vop1_dpp16.s`
- Purpose: assembler/encoding regression test for `gfx1250` VOP1-origin instructions that gain `e64_dpp` forms with DPP16 lane-control modifiers, plus a negative compatibility check against `gfx1200`.
- Important configuration: `llvm-mc -triple=amdgcn -mcpu=gfx1250 -mattr=+real-true16 -show-encoding`; failure path uses `not llvm-mc ... -mcpu=gfx1200` and `GFX12-ERR`. The `+real-true16` mode matters because many operands are explicit low/high half selections like `v5.l`, `v5.h`, `v128.h`.
- Important symbols/features covered: DPP16 controls `quad_perm`, `row_mirror`, `row_half_mirror`, `row_shl`, `row_shr`, `row_ror`, `row_share`, `row_xmask`, plus modifier bits `mul`, `div`, `bound_ctrl`, `fi`, `clamp`, `op_sel`, `byte_sel`. Instruction families include transcendental/math (`v_tanh_*`, `v_rcp_bf16`, `v_sqrt_bf16`, `v_rsq_bf16`, `v_log_bf16`, `v_exp_bf16`, `v_sin_bf16`, `v_cos_bf16`), format conversion (`v_cvt_*bf16/*bf8/*fp8`), packing (`v_cvt_pk_*`), and saturation pack ops (`v_sat_pk4_*`).
- Dependencies/integration role: depends on `llvm-mc` parsing, AMDGPU opcode tables, operand validation, pretty-printing, and exact byte encodings consumed by `FileCheck`. It is part of MC-layer ISA coverage, not execution semantics.
- Risks: heavily auto-generated and repetitive, so drift can hide missing corner cases; it proves assembler acceptance and exact encoding text, but not runtime behavior. Some checks implicitly verify canonical printing, so formatting changes can break tests even if encoding logic is correct.
- Study notes: the file is useful for mapping how DPP16 modifiers are packed into the trailing encoding bytes, how half-register operands trigger `op_sel`, and which new `gfx1250` opcodes are rejected on `gfx1200`.
