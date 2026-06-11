# Research: sources/llvm-project/llvm/test/MC/AMDGPU/atomic-fadd-insts.s

Source group: `group-006754-1bb56b82b8cf`
Grouped report: `Docs/researches/groups/group-006754-1bb56b82b8cf_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/atomic-fadd-insts.s`
Purpose: encoding and validation coverage for floating-point buffer/global atomic add instructions on gfx908.
Important symbols/configuration: `buffer_atomic_add_f32`, `buffer_atomic_pk_add_f16`, `global_atomic_add_f32`, `global_atomic_pk_add_f16`; varied SGPR bases, offsets, `idxen/offen`, literals, and cache modifiers.
Dependencies/integration: tests instruction encoding plus operand-policy rules like rejecting `glc` on these forms while allowing `slc`.
Risks/study notes: mixes positive and negative cases in one file; modifier legality is as important as opcode bits here.
