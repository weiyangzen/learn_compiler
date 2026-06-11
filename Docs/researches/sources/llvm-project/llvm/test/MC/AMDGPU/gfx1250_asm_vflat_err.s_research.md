# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vflat_err.s

Source group: `group-006806-ed2951a839a0`
Grouped report: `Docs/researches/groups/group-006806-ed2951a839a0_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vflat_err.s`
Purpose: negative assembler tests for gfx1250 flat/global/scratch operand validation. Important checks cover unsupported `scale_offset`, invalid `th:` values for load vs store async instructions, and atomic-return rules such as `th:TH_ATOMIC_RETURN` requiring a destination operand. Dependencies are the diagnostic path of `llvm-mc`, strict whitespace matching, and line/column-sensitive caret diagnostics. Integration role: locks down parser semantic checks, not just encoding tables. Risks/study notes: this is high-value behavior because diagnostics can drift when operand classes are generalized; the file also documents instruction-class-specific policy boundaries more clearly than positive tests.
