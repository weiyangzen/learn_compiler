# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_wmma_w64.s

Source group: `group-006764-d896ef9cbf57`
Grouped report: `Docs/researches/groups/group-006764-d896ef9cbf57_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_wmma_w64.s`
- Purpose: wave64 counterpart to the previous file, validating GFX1170 WMMA/SWMMAC assembly semantics under `+wavefrontsize64`.
- Configuration: runs `llvm-mc -triple=amdgcn -mcpu=gfx1170 -mattr=+wavefrontsize64`, again with encoding and error-check passes.
- Important symbols/patterns: same instruction families as the wave32 test, but register tuple widths shrink for wave64, e.g. `v_wmma_f32_16x16x16_f16` uses `v[4:7]` outputs instead of wider wave32 tuples. `index_key` ranges on SWMMAC are broader here for several ops (`1`, `2`, `3` accepted).
- Dependencies/integration: tied to assembler logic that specializes operand packing and register-count expectations by wavefront size, not just by opcode mnemonic.
- Risks covered: regressions where wave32 tuple sizing leaks into wave64 mode, incorrect acceptance/rejection of `index_key`, or wrong encoding deltas from the `+wavefrontsize64` feature bit.
- Study notes: compare this file directly with the wave32 version to see which semantics are wave-size dependent. The strongest signals are output/input register ranges and `index_key` legality for SWMMAC; many modifier rejection rules otherwise remain identical.
