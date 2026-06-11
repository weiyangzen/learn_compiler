# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_sopk_alias.s

Source group: `group-006856-06a0f3a9d27d`
Grouped report: `Docs/researches/groups/group-006856-06a0f3a9d27d_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_sopk_alias.s`
Purpose: alias regression for `SOPK` mnemonics.

Important symbols/configuration: verifies `s_addk_i32` prints/encodes as `s_addk_co_i32`, and `s_call_b64` as `s_call_i64`.

Dependencies/integration role: depends on alias tables in the AMDGPU assembler/disassembler. It protects user-facing compatibility syntax while ensuring canonical printer output stays on the non-alias form.

Risks/study notes: tiny file, so alias coverage is intentionally narrow. If alias handling changes elsewhere, this catches only these two spellings.
