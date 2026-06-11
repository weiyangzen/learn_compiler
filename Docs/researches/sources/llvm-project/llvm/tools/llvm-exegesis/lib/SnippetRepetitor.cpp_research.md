# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/SnippetRepetitor.cpp

Source group: `group-007203-28c94fbe98dd`
Grouped report: `Docs/researches/groups/group-007203-28c94fbe98dd_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/SnippetRepetitor.cpp`
- Purpose: implements repetition strategies that expand a snippet into enough dynamic instructions for measurement.
- Important symbols: `DuplicateSnippetRepetitor` duplicates instructions inline; `LoopSnippetRepetitor` builds a machine loop with a loop counter, optional unrolling, loop-block alignment, and liveness propagation; `SnippetRepetitor::Create()` selects by `Benchmark::RepetitionModeE`.
- Dependencies: uses `FunctionFiller`, `ExegesisTarget` loop helpers, `MachineBasicBlock`, `TargetLowering`, and branch probabilities.
- Integration role: benchmark runner asks a repetitor to build the measured function body; loop mode reserves aliasing registers of the loop counter, which feeds back into snippet generation.
- Risks: loop mode bails out to a trivial return if any snippet instruction is a terminator, so some requested repetition modes silently degrade; correctness depends on target-provided `setRegTo()` and `decrementLoopCounterAndJump()`.
- Study notes: `LoopBodySize` can force intra-loop duplication before the backedge, separate from overall `MinInstructions`.
