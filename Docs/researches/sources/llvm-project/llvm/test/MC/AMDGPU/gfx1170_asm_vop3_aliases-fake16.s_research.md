# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3_aliases-fake16.s

Source group: `group-006761-b26fca5099f5`
Grouped report: `Docs/researches/groups/group-006761-b26fca5099f5_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3_aliases-fake16.s`
- Purpose: alias-resolution test for GFX1170 VOP3 mnemonics in fake16 mode. It verifies that shorthand spellings assemble/disassemble as their canonical `_num` or renamed forms.
- Important configuration: `-mattr=-real-true16` with the same encode and round-trip disassembly pipeline used elsewhere.
- Important symbols: alias pairs are explicit in the checks, e.g. `v_min3_f32 -> v_min3_num_f32`, `v_max3_f16 -> v_max3_num_f16`, `v_med3_f16 -> v_med3_num_f16`, `v_minmax_* -> v_minmax_num_*`, `v_maxmin_* -> v_maxmin_num_*`, `v_max_f64 -> v_max_num_f64`, `v_min_f64 -> v_min_num_f64`.
- Dependencies and integration role: this sits on top of the same assembler/parser tables as the main VOP3 tests, but focuses on mnemonic aliasing rather than exhaustive operand coverage; the DPP examples also show aliasing for `_e64_dpp` forms.
- Risks/study notes: alias tests are compact but semantically important because disassembly is expected to normalize to canonical names. If canonical naming changes, these tests will fail even when raw encodings remain correct.
