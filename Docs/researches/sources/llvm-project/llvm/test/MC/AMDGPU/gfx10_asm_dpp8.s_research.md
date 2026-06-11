# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_asm_dpp8.s

Source group: `group-006756-34e2d4c87008`
Grouped report: `Docs/researches/groups/group-006756-34e2d4c87008_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_asm_dpp8.s`
- Purpose: exhaustive encoding test for GFX10 DPP8 syntax, again split by wave32/wave64 where condition-code operands differ.
- Important symbols/config: every instruction is expressed with `dpp8:[...]`, often duplicated with `fi:1`; coverage includes many VOP1/VOP2 forms, `v_cndmask_b32`, carry-chain forms, `v_add/sub*_nc_u32`, `v_mac_f32`, and relative move instructions (`v_movrel*`).
- Integration/risk/study notes: this file complements the DPP16 suite by locking the alternate DPP8 encoding format and verifying that `fi` changes the leading opcode byte (`0xe9` vs `0xea`). It is especially useful for comparing wave-size-dependent `vcc_lo`/`vcc` operand rules and for spotting which instructions gained DPP8 aliases on GFX10.
