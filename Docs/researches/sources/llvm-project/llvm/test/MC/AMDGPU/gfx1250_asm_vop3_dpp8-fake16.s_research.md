# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vop3_dpp8-fake16.s

Source group: `group-006807-2d071a2f4db9`
Grouped report: `Docs/researches/groups/group-006807-2d071a2f4db9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vop3_dpp8-fake16.s`
Purpose: positive/negative coverage for gfx1250 VOP3 instructions in DPP8 form under fake16 syntax, with explicit rejection on `gfx1200`.

Important symbols/configuration: the first `RUN` uses `gfx1250 -mattr=-real-true16`; the second uses `gfx1200` and checks `GFX12-ERR`. Instead of DPP16 row/quad controls, this file uses `dpp8:[...]` lane maps and occasionally `fi`. It still covers modifiers like `bitop3`, `clamp`, `mul`, `div`, and `op_sel`.

Dependencies: LLVM MC parsing/encoding for DPP8 lane lists, gfx1250 feature gating, FileCheck error matching, and the same VOP3 backend instruction tables used by the non-DPP and DPP16 tests.

Integration role: completes the DPP coverage for fake16 mode by validating DPP8 encodings across representative VOP3 families: bit operations, min/max adds, packed bf16/f16 conversions, fp8/bf8 conversions, and packed shift instructions.

Risks: DPP8 lane arrays are visually repetitive and easy to misread. As with the DPP16 tests, the negative path depends on stable diagnostic phrasing. There is no real-true16 DPP8 file in this work item subset, so this chunk alone only demonstrates fake16 coverage.

Study notes: treat this as the DPP8 analogue of the DPP16 fake16 file. The major distinction is the compact `dpp8:[...]` permutation encoding rather than the richer row/quad/bank controls of DPP16.
