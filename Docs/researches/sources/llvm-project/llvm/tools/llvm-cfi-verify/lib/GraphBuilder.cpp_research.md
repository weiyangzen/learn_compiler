# Research: sources/llvm-project/llvm/tools/llvm-cfi-verify/lib/GraphBuilder.cpp

Source group: `group-007199-0f29a9105884`
Grouped report: `Docs/researches/groups/group-007199-0f29a9105884_research.md`

## `sources/llvm-project/llvm/tools/llvm-cfi-verify/lib/GraphBuilder.cpp`
- Purpose: builds a backward control-flow graph around one indirect control-flow instruction so `llvm-cfi-verify` can decide whether a CFI trap-guarding branch protects it.
- Important symbols/configuration: global CLI-backed limits `SearchLengthForUndef` and `SearchLengthForConditionalBranch`; `GraphResult::flattenAddress()` linearizes a discovered path via `IntermediateNodes`; `printToDOT()` emits graph edges for debugging.
- Dependencies: heavily depends on `FileAnalysis` query APIs such as `getIndirectInstructions()`, `getDirectControlFlowXRefs()`, `getDefiniteNextInstruction()`, `isCFITrap()`, `willTrapOnCFIViolation()`, plus MC-layer branch classification/evaluation from `MCInstrInfo` and `MCInstrAnalysis`.
- Integration role: `buildFlowGraph()` seeds traversal only for known indirect instructions; `buildFlowGraphImpl()` walks incoming xrefs, records sequential/unconditional edges in `IntermediateNodes`, turns conditional branches into `ConditionalBranchNode`s, and marks unresolved/cyclic/depth-limited paths as `OrphanedNodes`; `buildFlowsToUndefined()` follows the “other side” of a conditional branch to see whether it deterministically ends in a trap.
- Risks and study notes: cycle handling looks imperfect because `OpenedNodes.count(Address)` appends an orphan but does not immediately return, so cyclic paths can keep being processed; graph correctness depends on `evaluateBranch()` succeeding for all direct branches; cross-DSO slowpath recognition is heuristic and only checks the immediately previous sequential instruction.
