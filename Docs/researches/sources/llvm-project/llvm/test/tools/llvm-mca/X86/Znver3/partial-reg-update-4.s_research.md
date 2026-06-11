# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/partial-reg-update-4.s

Source group: `group-007163-018431068e97`
Grouped report: `Docs/researches/groups/group-007163-018431068e97_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/partial-reg-update-4.s`
- Purpose: validates that `lzcntw %ax,%bx` remains falsely dependent on `%bx` after `imulw %ax,%bx`.
- Important symbols/configuration: `imulw`, `lzcntw`, `addw` loop; `-iterations=1500`, `-timeline-max-iterations=7`.
- Dependencies: Znver3 partial-register tracking, `lzcntw` scheduling, and `FileCheck`.
- Integration role: captures a stricter serialization pattern than `partial-reg-update-3.s` because the 3-cycle `imulw` sits on the same partial destination chain before `lzcntw` and `addw`.
- Risks: this kind of bug can be masked if only steady-state throughput is examined; the detailed timeline is needed to catch the false dependency between unrelated logical sources.
- Study notes: total cycles jump to 7503, and the comment explains why: `lzcntw` is not waiting on `%ax`, it is waiting on the old `%bx` state.
