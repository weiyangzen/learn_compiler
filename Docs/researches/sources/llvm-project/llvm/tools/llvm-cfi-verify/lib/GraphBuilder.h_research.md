# Research: sources/llvm-project/llvm/tools/llvm-cfi-verify/lib/GraphBuilder.h

Source group: `group-007199-0f29a9105884`
Grouped report: `Docs/researches/groups/group-007199-0f29a9105884_research.md`

## `sources/llvm-project/llvm/tools/llvm-cfi-verify/lib/GraphBuilder.h`
- Purpose: declares the graph model and traversal entry points used by CFI verification.
- Important symbols/configuration: `ConditionalBranchNode` records branch head, target/fallthrough, whether a trap-like protected path was found, and whether the indirect CFI lies on the target side; `GraphResult` holds `BaseAddress`, `IntermediateNodes`, `OrphanedNodes`, and `ConditionalBranchNodes`.
- Dependencies: includes `FileAnalysis.h` and broad LLVM MC/object/support headers because traversal logic relies on decoded instruction metadata and branch analysis.
- Integration role: `GraphBuilder::buildFlowGraph()` is the public API consumed by the top-level tool; private helpers formalize the two-phase algorithm of reverse traversal plus forward trap search from conditional branches.
- Risks and study notes: header uses a global `using Instr = ...` alias outside namespaces, which broadens symbol leakage; comments establish the intended graph invariants, so they are the key reference when checking `validateCFIProtection()` behavior elsewhere.
