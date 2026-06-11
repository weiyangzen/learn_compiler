# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vdsdir_alias.s

Source group: `group-006818-8df758974c9c`
Grouped report: `Docs/researches/groups/group-006818-8df758974c9c_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vdsdir_alias.s`
- Purpose: alias coverage for user-facing LDS spellings that canonicalize to DS-direct instructions.
- Important configuration: same `llvm-mc ... -show-encoding` flow, but only two alias cases.
- Important symbols: `lds_direct_load` must print back as `ds_direct_load`; `lds_param_load` must print back as `ds_param_load`.
- Dependencies: alias tables in the AMDGPU assembler/disassembler plus `FileCheck`.
- Integration role: ensures older or alternate mnemonic spellings remain accepted while canonical output stays on the `ds_*` forms.
- Risks: small file but important compatibility guard; alias removal or printer changes would break external assembly sources.
- Study notes: this file is purely about mnemonic aliasing, not new semantics.
