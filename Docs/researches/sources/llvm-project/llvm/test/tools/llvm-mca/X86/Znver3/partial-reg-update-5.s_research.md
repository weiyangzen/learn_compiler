# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/partial-reg-update-5.s

Source group: `group-007163-018431068e97`
Grouped report: `Docs/researches/groups/group-007163-018431068e97_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/partial-reg-update-5.s`
- Purpose: isolates a partial-register stall on a single repeated `lzcntw %ax,%bx`.
- Important symbols/configuration: one-instruction loop, `-iterations=1500`, `-timeline-max-iterations=8`.
- Dependencies: Znver3 rename/dependency model for 16-bit destination writes and `FileCheck`.
- Integration role: ensures `llvm-mca` does not treat `lzcntw` as dependency-breaking just because `%bx` is not an explicit source.
- Risks: this is easy to miss in broader tests because throughput still looks clean at 1.0; only the loop-carried queue growth exposes the false dependence.
- Study notes: the comment marks this as a “partial register stall,” and the timeline confirms it by showing each successive iteration delayed one slot further.
