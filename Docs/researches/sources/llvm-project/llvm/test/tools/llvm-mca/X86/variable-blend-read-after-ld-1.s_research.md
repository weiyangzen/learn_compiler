# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/variable-blend-read-after-ld-1.s

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/variable-blend-read-after-ld-1.s`
Purpose: regression test for read-after-load timing of `vblendvps` when its mask operand is produced by a prior `vaddps`. Important symbols/configuration: runs on Intel, AMD Bulldozer/Jaguar, and Zen CPUs with timeline-only views; compares total cycles, uOp counts, dispatch width, and exact issue/execute timing. Dependencies/integration: checks how scheduling models encode variable-blend operand readiness and load-use interaction for a memory-source AVX instruction. Risks/study notes: uses minimal two-instruction sequences, so any operand-latency retuning shows up directly; Broadwell/Haswell/Sandy/Ivy/Skylake all expect similar critical-path behavior despite different uOp counts.
