# Research: sources/llvm-project/llvm/test/MC/AMDGPU/sopc.s

Source group: `group-006900-d99ef589ccc9`
Grouped report: `Docs/researches/groups/group-006900-d99ef589ccc9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/sopc.s`
- Purpose: Positive/negative coverage for `SOPC` scalar compare/control instructions, including 32-bit compares, VI-only 64-bit compares, and `gpr_idx` forms.
- Important symbols/config: `gpr_idx` aliases and expressions normalize to canonical printed forms like `gpr_idx(SRC0,SRC1,...)`; `s_setvskip` and `s_set_gpr_idx_on` are explicitly feature-gated.
- Dependencies: `llvm-mc`, `FileCheck`, GPU feature tables for `tahiti`, `fiji`, `gfx1010`.
- Integration role: Verifies encoding, pretty-print canonicalization, and generation-dependent enablement of `SOPC` instructions and VGPR-index control syntax.
- Risks: Canonical print order for `gpr_idx(...)` is semantically important; regressions may pass encoding but fail normalization or support gating.
- Study notes: Compare the same operand expressed numerically and structurally; the file exercises expression folding as much as raw opcodes.
