# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vopd_errs.s

Source group: `group-006853-69f6e2115e53`
Grouped report: `Docs/researches/groups/group-006853-69f6e2115e53_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vopd_errs.s`
- Purpose: negative MC test for GFX12 VOPD assembly diagnostics. It verifies that `llvm-mc` rejects illegal dual-issue operand mixes and points the caret at the intended offending operand.
- Important symbols/configuration: `RUN: not llvm-mc -triple=amdgcn -mcpu=gfx1200 ... | FileCheck %s -check-prefix=GFX12`; `--implicit-check-not=error:` ensures one expected diagnostic per case; `--strict-whitespace` makes caret-column checks exact.
- What it covers: two main rule sets.
  - “only one unique literal operand is allowed” across both halves of a `v_dual_* :: v_dual_*` instruction, including variants where the second conflicting literal appears in different operand positions and in `fmamk/fmaak` forms.
  - “violates constant bus restrictions” when a VOPD pair uses too many scalar-class inputs, counting SGPRs, literals, and implicit `vcc`; comments call out the `vcc_lo` special case because the implicit `vcc` is 64-bit.
- Dependencies/integration role: exercises the AMDGPU MC parser/validator for gfx1200 VOPD encoding rules rather than codegen; paired with positive feature tests to lock both acceptance and rejection behavior.
- Risks: very brittle to wording or caret-placement changes; several cases are intentionally redundant to pin diagnostic location semantics, so backend refactors can cause broad test churn.
- Study notes: this file is best read as a spec for assembler-side VOPD legality, especially literal de-duplication and constant-bus accounting.
