# Research: sources/llvm-project/llvm/lib/Transforms/Utils/FlattenCFG.cpp

Source group: `group-006689-a5f6712949f7`
Grouped report: `Docs/researches/groups/group-006689-a5f6712949f7_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/FlattenCFG.cpp`
- Purpose: performs local CFG flattening by combining chained/adjacent if-conditions and merging structurally identical if-regions.
- Important symbols: `FlattenCFGOpt`, `FlattenParallelAndOr` for parallel `and/or` branch synthesis, `MergeIfRegion` for collapsing repeated if-regions, `CompareIfRegionBlock` for legality/equivalence checks, and exported `llvm::FlattenCFG`.
- Dependencies/configuration: depends on `AliasAnalysis`, `ValueTracking::isSafeToSpeculativelyExecute`, `BasicBlockUtils`, `Local.h` helpers such as `GetIfCondition` and `InvertBranch`. `DEBUG_TYPE` is `flatten-cfg`.
- Integration role: simplifies control flow into fewer branches, enabling later simplification and canonicalization passes to see more direct boolean structure.
- Risks/limits: rejects PHIs, address-taken blocks, non-conditional predecessors, unsafe/speculation-hostile instructions, memory reads in compared blocks, and alias-uncertain memory writes. It mutates by splicing blocks and replacing discarded blocks with `unreachable`.
- Study notes: two separate patterns are recognized: chaining conditions into a parallel `or`/`and`, and merging sequential if-regions with identical bodies. Branch inversion is used to normalize mismatched then/else placement.
