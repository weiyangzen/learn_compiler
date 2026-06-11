# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/partial-reg-update-2.s

Source group: `group-007163-018431068e97`
Grouped report: `Docs/researches/groups/group-007163-018431068e97_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/partial-reg-update-2.s`
- Purpose: tests mixed-width partial-register update behavior across `imulq`, `lzcntw`, and `addl`.
- Important symbols/configuration: one straight-line region, `-iterations=1`, `-resource-pressure=false`, `-timeline`.
- Dependencies: partial-register dependency tracking in `llvm-mca`, Znver3 latency tables for `imulq` and `lzcntw`, and `FileCheck`.
- Integration role: demonstrates that a 16-bit write to `%bx` can force serialization after an earlier 64-bit `%rbx` producer, and that the later 32-bit `%ebx` consumer remains on the dependency chain.
- Risks: partial-register merge rules are architecture-specific and easy to oversimplify; a backend change that assumes 16-bit writes are dependency-breaking would invalidate this trace.
- Study notes: all three instructions are 1 uOp, but the queueing shows the important effect: the issue order is dominated by dependency modeling, not port pressure.
