# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_sop2_alias.s

Source group: `group-006855-c2d4c852cbb4`
Grouped report: `Docs/researches/groups/group-006855-c2d4c852cbb4_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_sop2_alias.s`

This companion MC test checks alias parsing and canonicalization for a small set of GFX13 SOP2 mnemonics. It uses the same `llvm-mc` + `FileCheck` + round-trip structure as the main SOP2 test, but focuses on whether legacy/alias spellings assemble to the canonical GFX13 opcode names.

Important visible alias mappings:
- `s_add_u32` -> `s_add_co_u32`
- `s_sub_u32` -> `s_sub_co_u32`
- `s_add_i32` -> `s_add_co_i32`
- `s_sub_i32` -> `s_sub_co_i32`
- `s_addc_u32` -> `s_add_co_ci_u32`
- `s_subb_u32` -> `s_sub_co_ci_u32`
- `s_andn2_*` -> `s_and_not1_*`
- `s_orn2_*` -> `s_or_not1_*`
- `s_min_f32`/`s_max_f32` -> `s_min_num_f32`/`s_max_num_f32`
- `s_min_f16`/`s_max_f16` -> `s_min_num_f16`/`s_max_num_f16`
- `s_add_u64`/`s_sub_u64` -> `s_add_nc_u64`/`s_sub_nc_u64`

Dependencies and integration role:
- Depends on assembler alias definitions plus disassembler canonical naming in the AMDGPU MC layer.
- Protects source compatibility for older or shorthand mnemonics while ensuring the disassembler prints the backend’s chosen canonical instruction names.

Risks and study notes:
- Coverage is intentionally narrow: only one operand shape per alias is tested, so alias acceptance across special registers or literals is not verified here.
- This file is especially sensitive to canonical-name policy changes; a rename in disassembly output will break it even if opcode encoding is unchanged.
- Use this file together with the main SOP2 test: this one answers “does the alias normalize correctly?”, while `gfx13_asm_sop2.s` answers “does the canonical form encode/decode correctly?”
