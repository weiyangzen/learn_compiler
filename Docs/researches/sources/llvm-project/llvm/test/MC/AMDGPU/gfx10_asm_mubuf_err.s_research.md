# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_asm_mubuf_err.s

Source group: `group-006758-52cb33de3fa9`
Grouped report: `Docs/researches/groups/group-006758-52cb33de3fa9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_asm_mubuf_err.s`
- Purpose: negative MC test for illegal GFX10 MUBUF operand combinations, specifically rejecting `null` where a valid buffer resource descriptor is required.
- Configuration: `not llvm-mc -triple=amdgcn -mcpu=gfx1010 %s -filetype=null` pipes stderr into `FileCheck` with `--implicit-check-not=error:` so each case is expected to fail exactly once at the cited source column.
- Important symbols/patterns:
  - Covers the same broad MUBUF families as the positive file: atomics, scalar/vector loads, format loads, and stores.
  - The failing shape is consistent: instructions using `null` in the descriptor slot, e.g. `buffer_load_dword v5, v0, null, s3 ...`.
  - Error assertions pin line-relative column numbers like `:[[@LINE-1]]:27: error: invalid operand for instruction`.
- Dependencies: assembler diagnostics from `llvm-mc` and exact stderr matching from `FileCheck`.
- Integration role: protects parser/validator rules that distinguish legal SGPR descriptor tuples from illegal placeholder registers. This complements the positive encoding file by proving invalid forms are rejected rather than silently mis-encoded.
- Risks:
  - Diagnostic-column checks are brittle; small syntax or spacing changes can break the test without changing validation behavior.
  - All visible failures collapse to the same generic message, so this file does not enforce richer diagnostic specificity.
  - Coverage is narrow in failure mode: it focuses on `null` descriptors, not other malformed MUBUF combinations.
- Study notes:
  - Read this beside the positive MUBUF file: many lines are mirrored except for replacing the descriptor with `null`.
  - The distinction between `idxen` and `offen` is not the tested variable here; descriptor validity is.
