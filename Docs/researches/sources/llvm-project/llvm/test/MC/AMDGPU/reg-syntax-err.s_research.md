# Research: sources/llvm-project/llvm/test/MC/AMDGPU/reg-syntax-err.s

Source group: `group-006899-af274a5bde2f`
Grouped report: `Docs/researches/groups/group-006899-af274a5bde2f_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/reg-syntax-err.s`
Purpose: negative parser coverage for malformed register syntax, malformed lists, bad brackets, illegal ranges, mixed register kinds, and out-of-range indices. Important symbols/configuration: `NOVI` expectations capture precise parser errors like “expected a closing square bracket”, “registers in a list must be of the same kind”, and “first register index should not exceed second index.” Dependencies/integration: isolates the register parser independent of opcode legality by using simple `s_mov_*` and `v_add_f64` examples. Risks/study notes: this is a primary study file for LLVM’s AMDGPU register-list grammar and diagnostic wording.
