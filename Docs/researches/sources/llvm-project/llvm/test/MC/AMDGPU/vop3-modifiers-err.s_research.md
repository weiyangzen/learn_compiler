# Research: sources/llvm-project/llvm/test/MC/AMDGPU/vop3-modifiers-err.s

Source group: `group-006901-ff3a1f982590`
Grouped report: `Docs/researches/groups/group-006901-ff3a1f982590_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/vop3-modifiers-err.s`
- **Purpose:** Negative parser/semantic tests for malformed VOP3 modifier syntax and invalid modifier combinations.
- **Important symbols/configuration:** Single `RUN` line targets `tonga`; checks intentionally expect failures like `failed parsing operand`, “expected 'neg' modifier,” invalid literal/modifier combinations on `v_ceil_f64_e32`, and garbage output modifier text like `noXXXclamp`.
- **Dependencies:** Only assembler diagnostics matter here; `FileCheck` matches precise error columns and messages.
- **Integration role:** Guards parser edge cases so future grammar cleanups do not accidentally accept malformed modifier spellings or illegal e32 literal/modifier combinations.
- **Risks:** Extremely wording-sensitive. If parser recovery improves or messages are normalized, this file will need updates even if semantics stay correct.
- **Study notes:** The interesting distinction is syntactic failure versus semantic invalidity: some inputs fail token parsing, while others parse but violate encoding constraints.
