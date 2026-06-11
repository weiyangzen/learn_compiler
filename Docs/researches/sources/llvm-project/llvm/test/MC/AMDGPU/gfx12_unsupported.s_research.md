# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_unsupported.s

Source group: `group-006854-9ab0ba5175f0`
Grouped report: `Docs/researches/groups/group-006854-9ab0ba5175f0_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_unsupported.s`
- Purpose: target-feature gate test ensuring many legacy or removed instructions are rejected on `gfx1200`.
- Configuration: `not llvm-mc -triple=amdgcn -mcpu=gfx1200 %s -filetype=null`; checks include the GPU name in the expected diagnostic.
- Important symbols: unsupported buffer/flat/global atomics, cache invalidation ops, GDS/LDS instructions, old scalar compare-immediate and waitcnt forms, legacy `v_cmp*`, `v_dot2c`, `v_dual_*`, `v_fmac_legacy_f32`, and `v_mfma_*xf32`.
- Integration role: verifies backend feature tables and instruction availability masks, which matters for assembler compatibility and preventing invalid binaries from being accepted for GFX12.
- Notable nuance: most cases expect “instruction not supported on this GPU”, but a few validate other failure classes, such as `gds` modifier rejection and `flat_atomic_csub ... th:TH_ATOMIC_RETURN` being an “invalid instruction”.
- Risks: mixing unsupported-opcode checks with modifier-specific invalidity can make intent less uniform; any change in canonical GPU naming or diagnostic phrasing will break the test.
