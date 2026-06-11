# Research: sources/llvm-project/llvm/test/MC/AMDGPU/reg-syntax-extra.s

Source group: `group-006899-af274a5bde2f`
Grouped report: `Docs/researches/groups/group-006899-af274a5bde2f_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/reg-syntax-extra.s`
Purpose: tests permissive alternate register-list syntax and expression-based register indices, plus a few modern-only operands like `null`. Important symbols/configuration: examples include bracketed singleton/tuple aliases (`[ttmp5]`, `[exec_lo,exec_hi]`), arithmetic inside register indices, and normalization to canonical printed forms. Dependencies/integration: spans register parsing, operand canonicalization, and subtarget-specific availability (`flat_scratch`, `null`, `flat_load_*`). Risks/study notes: valuable for understanding how much syntax sugar the parser accepts; it also exposes GFX10-specific `ttmp` numbering differences in encodings.
