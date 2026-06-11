# Research: sources/llvm-project/llvm/test/MC/AMDGPU/mai-gfx950-err.s

Source group: `group-006897-54ae74d9a7df`
Grouped report: `Docs/researches/groups/group-006897-54ae74d9a7df_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/mai-gfx950-err.s`
Purpose: negative assembler test for `gfx950` MAI/MFMA forms, focused on operand legality, tuple-size validation, modifier validation, and a hardware-bug workaround around scale operands.

Important symbols/configuration: one `RUN:` line invokes `not llvm-mc -mcpu=gfx950 ... -filetype=null` and checks stderr with `FileCheck --implicit-check-not=error:`. The file targets `v_mfma_ld_scale_b32`, `v_mfma_f32_*_f8f6f4`, and `v_mfma_scale_f32_*_f8f6f4` forms. Repeated checks validate diagnostics for literal disallowance, constant-bus violations, invalid modifiers (`clamp`, `neg_lo`, `neg_hi`), wrong register tuple size for `cbsz`/`blgp`, and rejection of SGPR/inline-constant scale operands.

Dependencies: depends on the AMDGPU parser and semantic validator emitting precise, stable error text and caret locations. It also relies on gfx950-specific instruction definitions for tuple-size rules tied to `cbsz` and `blgp`.

Integration role: this is a safety net for assembler-side semantic checks, not encoding. It ensures illegal source forms are rejected before they can reach codegen or produce undefined hardware behavior. The comments explicitly note a “workaround a hardware bug”, so some rejections encode policy rather than pure syntax.

Risks: diagnostic-string sensitivity is high; minor wording changes will fail the test. The tuple-size matrix is dense and easy to desynchronize from backend rules if instruction definitions evolve. Because several checks intentionally probe overlapping failure modes, ordering of validator checks may matter.

Study notes: this file is useful for learning the assembler’s validation model. The `cbsz`/`blgp` errors imply that modifier legality depends on source tuple widths, not just opcode presence. The scale-operand section is especially important: SGPRs, special registers, and inline literals are intentionally banned even where ordinary operand parsing might accept them, showing backend policy layered over syntax.
