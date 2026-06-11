# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx7_err_pos.s

Source group: `group-006880-c49a27624073`
Grouped report: `Docs/researches/groups/group-006880-c49a27624073_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx7_err_pos.s`
- Purpose: targeted negative MC test for `llvm-mc` on `-triple=amdgcn -mcpu=bonaire`, verifying not just that parsing/validation fails on GFX7, but that the emitted diagnostic points at the expected source column.
- Important configuration: the `RUN:` line pipes stderr through `FileCheck` with `--strict-whitespace`, `--implicit-check-not=error:`, and `not llvm-mc ... -filetype=null`; this makes the file a pure diagnostic-position test with exact caret alignment requirements.
- Important symbols/patterns: every invalid assembly line is followed by `CHECK`, `CHECK-NEXT`, `CHECK-NEXT` triplets that assert the error text, the echoed source line, and the caret line. `[[ @LINE-1 ]]` ties each diagnostic to the immediately preceding instruction.
- Covered cases: unsupported SMRD cache-policy modifiers (`glc`, `slc`), unsupported `d16` image modifier, unsupported integer `clamp`, unsupported literal operand form, and invalid `op_sel` operands on `v_alignbit_b32` / `v_alignbyte_b32`.
- Dependencies/integration role: depends on the AMDGPU MC assembler, operand parser, feature gating for Bonaire/GFX7, and diagnostic formatting. It complements broader “unsupported instruction” coverage by pinning exact user-facing error locations.
- Risks/study notes: this test is intentionally brittle to diagnostic formatting and spacing changes because caret columns are part of the contract. It is useful when changing parser tokenization or operand validation, especially for suffix/modifier handling where the exact blamed token matters.
