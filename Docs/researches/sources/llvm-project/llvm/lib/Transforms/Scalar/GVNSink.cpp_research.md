# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/GVNSink.cpp

Source group: `group-006673-4e9ce6764dbf`
Grouped report: `Docs/researches/groups/group-006673-4e9ce6764dbf_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/GVNSink.cpp`
Implements `GVNSinkPass`, which sinks equivalent instruction suffixes from predecessor blocks into a common successor to reduce static instruction count and expose if-conversion. Unlike standard GVN, it uses a post-value-numbering notion where equivalence is driven by identical use structure rather than identical operand structure.

Important symbols/configuration:
- `SinkingInstructionCandidate` scores a possible sink by blocks covered, instructions sunk, PHIs needed, memory instructions, and split-edge penalty.
- `ModelledPHI` is a structural representation of existing or hypothetical PHIs, used to decide whether a sunk suffix is representable.
- Local `ValueTable` assigns numbers from `InstructionUseExpr`, which hashes sorted uses and memory-following state via `getMemoryUseOrder()`.
- Driver flow: `sinkBB()`, `analyzeInstructionForSinking()`, `sinkLastInstruction()`, `foldPointlessPHINodes()`.

Dependencies/integration:
- Uses `LockstepReverseIterator` to walk predecessor instruction streams in parallel from the end.
- Can split predecessor sets via `SplitBlockPredecessors` if only a subset of predecessors participates.
- Reuses `GVNExpression` helpers and generic local/CSE metadata merging utilities.
- New PM returns `PreservedAnalyses::none()` on change.

Risks/limitations:
- Only handles join blocks with at least two suitable predecessors and mostly simple terminators; otherwise it bails out.
- Refuses instructions whose semantics are fragile under movement (`PHI`, EH pad, `alloca`, token types).
- Memory equivalence is approximate and specialized to the sinking pattern; `getMemoryUseOrder()` assumes a narrow structural setting.
- Sinking requires inserted PHIs to be type-consistent and representable; indirect-call creation is explicitly blocked.

Study notes:
- This pass is effectively the mirror image of hoisting/PRE: it finds common suffixes just above a merge.
- Candidate quality is not “sink as much as possible” blindly; it trades instruction duplication removed against PHI creation and edge-splitting.
- The post-use numbering is the key abstraction difference from `GVN.cpp`.
