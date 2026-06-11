# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/vec-logic-read-after-ld-1.s

Source group: `group-007095-c2d6ab003854`
Grouped report: `Docs/researches/groups/group-007095-c2d6ab003854_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/vec-logic-read-after-ld-1.s`
- Purpose: one-iteration timeline test for an XMM logical op reading the result of a prior vector arithmetic op while also using a memory operand.
- Important configuration: `-iterations=1 -timeline -resource-pressure=false`; keeps output focused on dependency timing.
- Important symbols/data: `vaddps` produces `%xmm1`, then `vandps (%rdi), %xmm1, %xmm2` consumes it; the second instruction has load latency but zero “ready wait” in the summary, implying the critical wait is mostly hidden behind memory execution timing in this model.
- Dependencies/integration: validates read-after-write scheduling and memory-op timing for 128-bit vector ops on BdVer2.
- Risks/study notes: because resource-pressure output is disabled, this file is only about timeline behavior; pair it with the YMM sibling to compare width effects.
