# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_smem_err.s

Source group: `group-006804-e0b2054d4877`
Grouped report: `Docs/researches/groups/group-006804-e0b2054d4877_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_smem_err.s`
Purpose: negative tests for illegal SMEM modifier combinations on GFX1250 itself.

Important symbols/configuration: `s_buffer_load_i8 ... scale_offset` must fail because that modifier is unsupported for the instruction; `s_prefetch_data` rejects both `nv` and `scale_offset` in the tested operand slot.

Dependencies: `llvm-mc`/`FileCheck` with strict-whitespace diagnostics.

Integration role: complements the positive SMEM coverage by pinning error messages and caret locations for bad modifier use.

Risks: without these tests, parser broadening could accidentally accept modifiers generically instead of per-instruction. Diagnostic specificity is also under test.

Study notes: failures are phrased as either “not supported for this instruction” or generic “invalid operand for instruction,” indicating distinct validation paths.
