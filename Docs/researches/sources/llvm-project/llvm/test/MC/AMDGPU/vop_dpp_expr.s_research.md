# Research: sources/llvm-project/llvm/test/MC/AMDGPU/vop_dpp_expr.s

Source group: `group-006901-ff3a1f982590`
Grouped report: `Docs/researches/groups/group-006901-ff3a1f982590_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/vop_dpp_expr.s`
- **Purpose:** Small expression-evaluation companion to `vop_dpp.s`, proving that assembler expressions are accepted inside DPP control operands.
- **Important symbols/configuration:** Defines simple constants `zero`, `one`, `two` and uses arithmetic in `quad_perm`, `row_shl`, `row_shr`, `row_ror`, `wave_*`, `row_bcast`, `row_mask`, `bank_mask`, and `bound_ctrl`.
- **Dependencies:** Relies on `llvm-mc` expression folding before DPP operand validation, plus `FileCheck` exact canonical encodings.
- **Integration role:** Guards the parser/evaluator boundary so DPP operands are not limited to raw literals.
- **Risks:** Small but precise; if expression folding or operand normalization changes, every line likely changes. The `bound_ctrl:1-1` case also reinforces the special “encoded as 1” behavior from the main DPP file.
- **Study notes:** This file is mainly about parser convenience, not new instruction semantics. It is useful when studying how symbolic arithmetic feeds into AMDGPU-specific operand parsers.
