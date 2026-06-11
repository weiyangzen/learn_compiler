# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vop2_dpp8.s

Source group: `group-006863-fff29239ce82`
Grouped report: `Docs/researches/groups/group-006863-fff29239ce82_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vop2_dpp8.s`
- Purpose: parallel MC regression test for the GFX13 DPP8 encoding path for VOP2 instructions, with exact byte checks and wave-size-dependent error coverage.
- Important configuration: same `llvm-mc` target setup as the DPP16 file, again split by `+wavefrontsize32` and `+wavefrontsize64`. Error runs use `-filetype=null` and `not` to validate diagnostics instead of encodings.
- Important symbols and forms: every positive case uses `dpp8:[...]`, mainly the reverse-lane pattern `[7,6,5,4,3,2,1,0]`, plus a zeroed pattern `[0,0,0,0,0,0,0,0]` for edge registers like `v255` and `v127.l`. The file also toggles `fi:1` vs `fi:0`, and the encoding deltas show that `fi` changes the first byte (`0xe9` vs `0xea`) while preserving the selector payload.
- Dependencies/integration role: this is a focused parser/encoder contract for DPP8 operand syntax, DPP8 control packing, alias normalization to `_dpp`, and wave-size validation for `vcc_lo`/`vcc` carry and `v_cndmask_b32` forms. It complements the DPP16 file by covering the shorter DPP encoding family with fewer control knobs.
- Risks: because DPP8 syntax encodes lane selection as a compact literal vector, parser or printer off-by-one bugs would silently change semantics while still looking plausible. The same wave-size split applies here: `vcc_lo` variants are rejected in W64 mode and `vcc` variants are rejected in W32 mode.
- Study notes: unlike DPP16, there are no `row_mask`/`bank_mask` printbacks here; the test is mainly about selector packing and `fi`. The edge-register cases are useful for seeing how low-half true16 operands (`v127.l`) and full VGPR maxima (`v255`) are serialized.
