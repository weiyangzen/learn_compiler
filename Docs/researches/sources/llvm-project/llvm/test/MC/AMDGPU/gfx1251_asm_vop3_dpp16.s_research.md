# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1251_asm_vop3_dpp16.s

Source group: `group-006813-6a24d0982314`
Grouped report: `Docs/researches/groups/group-006813-6a24d0982314_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1251_asm_vop3_dpp16.s`
- Purpose: positive MC coverage for `gfx1251` VOP3 `e64_dpp` encodings, again gated off for `gfx1250`.
- Important symbols/config: checks normalized mnemonics with `_e64_dpp`; exercises 3-operand and 4-operand forms, scalar operands in mixed positions (`s2`), immediates, and optional `fi`.
- Dependencies/integration: covers arithmetic, f64 div helpers, mixed scalar/vector MAD/coissue-style ops, 64-bit min/max, shifts, and widened MAD variants. This links DPP16 support to VOP3 encoder paths, not only VOP2 aliases.
- Risks: dense opcode matrix means a table-index or operand-class bug could break only a subset; immediate-vs-register coverage is present but still sparse per opcode.
- Study notes: shows default DPP16 expansion behavior on `gfx1251`: when only `row_share` is given, emitted text still materializes default `row_mask:0xf bank_mask:0xf`.
