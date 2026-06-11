# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-mmx.s

Source group: `group-007160-442d9c49c642`
Grouped report: `Docs/researches/groups/group-007160-442d9c49c642_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-mmx.s`
- Purpose: covers legacy MMX instructions on Znver2, including data moves, arithmetic, compares, packs, shifts, unpacking, logic ops, and `emms`.
- Important symbols/config: mixes GPR<->MMX transfers, memory loads/stores, immediate and register-controlled shifts, and the side-effecting `emms` state-clear instruction.
- Dependencies/integration: validates that `llvm-mca` still has stable scheduling/resource data for legacy MMX encodings and that they map onto Znver2 FPU resources rather than integer ALUs.
- Notable visible behavior: many MMX arithmetic/logical ops mirror AVX2 integer timings on `Zn2FPU*`; moves to/from memory have AGU-only pressure for the memory side; `emms` is marked side-effecting with balanced FPU pressure.
- Risks/study notes: MMX is legacy and easy to neglect, so this file is useful for regression protection; timings for MMX-GPR transfers and state-management instructions are especially model-sensitive.
