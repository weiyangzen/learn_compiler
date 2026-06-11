# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/default-iterations.s

Source group: `group-007183-a689a069dd49`
Grouped report: `Docs/researches/groups/group-007183-a689a069dd49_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/default-iterations.s`
Purpose: verifies iteration defaulting. Omitting `-iterations` or passing `-iterations=0` must mean 100 iterations, while `-iterations=1` produces the single-iteration summary; per-instruction metrics stay constant. Integration role: CLI default semantics.
