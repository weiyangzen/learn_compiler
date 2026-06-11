# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vbuffer_mtbuf_alias.s

Source group: `group-006856-06a0f3a9d27d`
Grouped report: `Docs/researches/groups/group-006856-06a0f3a9d27d_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vbuffer_mtbuf_alias.s`
Purpose: alias regression for typed-buffer `d16` mnemonic spellings.

Important symbols/configuration: verifies `tbuffer_load_format_d16_*` aliases canonicalize to `tbuffer_load_d16_format_*`, and similarly for stores.

Dependencies/integration role: depends on alias tables layered on top of the MTBUF instruction definitions. It preserves alternate source syntax while forcing canonical disassembly to the primary mnemonic family.

Risks/study notes: small and focused; useful mainly as a guard against accidental alias removal during opcode-table refactors.
