# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3p_aliases.s

Source group: `group-006763-4f43ea746067`
Grouped report: `Docs/researches/groups/group-006763-4f43ea746067_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3p_aliases.s`
Purpose: alias/canonicalization test for shorthand VOP3P mnemonics.

Important symbols/configuration: `v_pk_min_f16` must print as `v_pk_min_num_f16`; `v_pk_max_f16` must print as `v_pk_max_num_f16`.

Dependencies/integration: tied to alias tables and disassembler canonical mnemonics.

Risks/study notes: small but important for user-facing syntax stability; alias regressions often show up as assembly acceptance failures or changed disassembly text.
