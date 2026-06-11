# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vbuffer_mtbuf_err.s

Source group: `group-006816-08288b9e207c`
Grouped report: `Docs/researches/groups/group-006816-08288b9e207c_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vbuffer_mtbuf_err.s`
- Purpose: dedicated negative test for invalid MTBUF operands, focused on rejecting `null` in the resource-descriptor position across load/store width variants.
- Important symbols/configuration: every case uses `v0` with `offen offset:4095` and varies only mnemonic family (`load/store`, `d16/non-d16`, `x/xy/xyz/xyzw`). FileCheck asserts exact line/column diagnostics such as `error: invalid operand for instruction`.
- Dependencies/integration role: depends on parser-side operand class validation and stable diagnostic locations from `llvm-mc`. It complements the larger MTBUF file by isolating one specific illegal operand pattern.
- Risks/study notes: because the checks include column numbers, even parser tokenization changes can break this file. That makes it useful for catching diagnostic regressions, but also slightly brittle compared with error-string-only tests.
