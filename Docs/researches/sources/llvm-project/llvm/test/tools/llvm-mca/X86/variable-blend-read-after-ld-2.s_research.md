# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/variable-blend-read-after-ld-2.s

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/variable-blend-read-after-ld-2.s`
Purpose: same scenario as `...-1.s`, but the producer writes `%xmm2`, a different source position in `vblendvps`. Important symbols/configuration: only the first `vaddps` destination changes from `%xmm1` to `%xmm2`; expected results remain identical across CPUs. Dependencies/integration: verifies that the scheduler treats the relevant vector input dependence equivalently regardless of which explicit source register is produced. Risks/study notes: because the expected output matches file 1, this is mainly guarding operand-index bookkeeping in the instruction model.
