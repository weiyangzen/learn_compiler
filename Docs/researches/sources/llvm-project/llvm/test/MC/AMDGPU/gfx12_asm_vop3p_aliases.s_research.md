# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop3p_aliases.s

Source group: `group-006844-b43dfc6fb12c`
Grouped report: `Docs/researches/groups/group-006844-b43dfc6fb12c_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop3p_aliases.s`
- Purpose: alias/canonicalization test for a few GFX12 VOP3P mnemonic synonyms.
- Important configuration: two `RUN` lines cover `gfx1200` and `gfx1310` with wave32.
- Important symbols/patterns: `v_dot4_i32_i8` canonicalizes to `v_dot4_i32_iu8`; `v_dot8_i32_i4` to `v_dot8_i32_iu4`; `v_pk_max_f16` to `v_pk_max_num_f16`; `v_pk_min_f16` to `v_pk_min_num_f16`.
- Dependencies: assembler alias table plus FileCheck against the canonical printed mnemonic/encoding.
- Integration role: protects user-facing shorthand compatibility while asserting the backend’s normalized opcode names.
- Risks: very small scope; alias drift outside these four mnemonics would not be caught here.
- Study notes: this file is about naming, not new encodings. The same bytes should result; only the accepted front-end spelling differs.
