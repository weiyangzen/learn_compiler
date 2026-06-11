# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_wmma_w32.s

Source group: `group-006764-d896ef9cbf57`
Grouped report: `Docs/researches/groups/group-006764-d896ef9cbf57_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_wmma_w32.s`
- Purpose: MC assembler coverage for GFX1170 wave32 WMMA/SWMMAC instructions. It verifies both accepted encodings and rejected operand/modifier combinations.
- Configuration: Runs `llvm-mc -triple=amdgcn -mcpu=gfx1170` with `-show-encoding` and a negative parse run checked by `FileCheck` prefixes `GFX1170` and `GFX1170-ERR`.
- Important symbols/patterns: exercises `v_wmma_*` and `v_swmmac_*` families across `f16`, `bf16`, `fp8`, `bf8`, `iu8`, `iu4`; checks modifiers `clamp`, `neg_lo`, `neg_hi`, `index_key`, `op_sel`, `op_sel_hi`; checks literal accumulator forms like trailing `1` and `1.0`.
- Dependencies/integration: depends on AMDGPU instruction definitions, operand validators, literal/immediate handling, wave32 register tuple sizing, and exact encoder bit placement. It is effectively a spec for assembler acceptance rules.
- Risks covered: wrong wave32 register grouping, illegal acceptance of SGPR/immediate sources, bad modifier legality by opcode class, incorrect `index_key` ranges, and mismatched encoding bytes for negation/clamp bits.
- Study notes: the file is structured by opcode family and operand type. Floating WMMA ops reject `clamp`, while integer WMMA and some SWMMAC forms accept it. FP8/BF8 WMMA allow only specific negation lanes, unlike f16/bf16 variants. SWMMAC differs from WMMA by allowing `index_key` on many 16x16x32 forms and by rejecting literal accumulator operands entirely.
