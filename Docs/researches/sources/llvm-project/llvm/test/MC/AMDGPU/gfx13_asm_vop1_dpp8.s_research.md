# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vop1_dpp8.s

Source group: `group-006861-89d5b253bfa5`
Grouped report: `Docs/researches/groups/group-006861-89d5b253bfa5_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vop1_dpp8.s`
- Purpose: positive MC tests for GFX13 VOP1 instructions with DPP8 lane-permute syntax, again validating both encode and disassemble paths.
- Configuration: same toolchain setup as the DPP16 file (`llvm-mc`, `gfx1310`, `+real-true16`), but here checks are centered on `dpp8:[...]` forms instead of row/bank masks.
- Important visible symbols: `dpp8:[7,6,5,4,3,2,1,0]`, `dpp8:[0,0,0,0,0,0,0,0]`, and a few alternate patterns such as `[0,1,2,3,4,5,6,7]`; `fi` is explicitly toggled and visibly changes encodings (`0xe9` vs `0xea` leading byte pattern in many cases). Subregister operands (`v5.l`, `v5.h`) and packed/FP8/BF8 instructions are also covered.
- Coverage shape: it samples the same broad VOP1 opcode space as the DPP16 test, but with a smaller operand surface because DPP8 has a single permutation vector rather than the DPP16 row/bank control set. Alias canonicalization is also verified here (`v_ffbh_*`, `v_ffbl_*`, `v_cvt_rpi_i32_f32`).
- Dependencies/integration role: exercises the same AMDGPU MC encode/decode pipeline, specifically the DPP8 operand parser/printer and binary encoding layout for gfx13 VOP1 instructions.
- Risks/study notes: coverage is representative rather than exhaustive for all DPP8 permutations; exact encodings are brittle by design, so backend bitfield changes will cause broad churn; compare this file with the DPP16 variant to understand which controls are unique to DPP8 and which opcode behaviors are shared.
