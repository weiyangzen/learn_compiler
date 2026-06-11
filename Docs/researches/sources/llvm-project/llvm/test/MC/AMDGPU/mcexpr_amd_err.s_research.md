# Research: sources/llvm-project/llvm/test/MC/AMDGPU/mcexpr_amd_err.s

Source group: `group-006898-72837bbb2f27`
Grouped report: `Docs/researches/groups/group-006898-72837bbb2f27_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/mcexpr_amd_err.s`
- Purpose: negative companion to `mcexpr_amd.s`, validating parser diagnostics for malformed `max(...)` and `or(...)` expressions.
- Important configuration: `llvm-mc ... -filetype=null` must fail, and `FileCheck` matches both parser-local errors and the generic trailing `missing expression` diagnostics.
- Important symbols/cases: empty argument lists, trailing commas, leading commas, doubled commas, missing commas, missing closing parens, and missing required `(` after `max`.
- Dependencies/integration: depends on error recovery quality in the AMDGPU expression parser, not just rejection.
- Risks/study notes: diagnostic wording is part of the contract here, so parser refactors can break tests even when syntax rejection remains correct. One check prefix is lowercase `asm` in a comment, which is visually inconsistent but likely harmless because the real check line uses `ASM`.
