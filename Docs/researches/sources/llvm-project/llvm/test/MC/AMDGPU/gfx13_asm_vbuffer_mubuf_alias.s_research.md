# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vbuffer_mubuf_alias.s

Source group: `group-006857-63335311841d`
Grouped report: `Docs/researches/groups/group-006857-63335311841d_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vbuffer_mubuf_alias.s`
Purpose: alias/canonicalization test ensuring alternate AMDGPU mnemonic spellings assemble to the canonical GFX13 VBUFFER/MUBUF mnemonics and encodings.

- Configuration is simpler than the main file: only positive `gfx1310` assembly and round-trip disassembly are checked. There is no negative older-GPU coverage here.
- Important symbols are alias mnemonics such as `buffer_load_dword`, `buffer_store_byte`, `buffer_atomic_add`, `buffer_atomic_fmax`, and their canonical checked forms like `buffer_load_b32`, `buffer_store_b8`, `buffer_atomic_add_u32`, `buffer_atomic_max_num_f32`.
- The file covers several alias classes: width aliases (`dword`, `dwordx2/x3/x4`), signed/unsigned byte/short aliases, d16 format aliases, store aliases, and atomic aliases including `_x2` width expansion for 64-bit atomics.
- Integration role: this protects the assembler parser and disassembler/printer normalization rules. It verifies that legacy or user-friendly spellings still map onto the backend’s canonical opcode names without changing encodings.
- Dependencies are the same LLVM MC/FileCheck toolchain pieces as above, but the primary coupling is to mnemonic alias tables in the AMDGPU assembler/printer logic.
- Risks: because expected output is canonicalized, this file checks normalization more than semantic distinctness. If an alias is accepted but routed to the wrong canonical opcode with the same surface spelling pattern, only encoding mismatches would catch it. Lack of negative tests means unsupported aliases on other targets are not exercised here.
- Study notes: use this file as the mapping glossary for the larger canonical test. When reading AMDGPU docs or older tests, these alias pairs explain how front-end spellings collapse into `b32/b64/...`, `d16_*`, and typed atomic canonical names.
