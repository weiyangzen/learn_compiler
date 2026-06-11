# Research: sources/llvm-project/llvm/unittests/Analysis/LazyCallGraphTest.cpp

Source group: `group-007227-8756b69430ae`
Grouped report: `Docs/researches/groups/group-007227-8756b69430ae_research.md`

## `sources/llvm-project/llvm/unittests/Analysis/LazyCallGraphTest.cpp`
Purpose: large regression/behavior suite for `LazyCallGraph`, covering graph formation, SCC/RefSCC structure, dynamic mutation APIs, function deletion/replacement, and split-function updates.

Important symbols/configuration:
- `parseAssembly` parses IR and fatally errors on malformed test input.
- `DiamondOfTriangles` and `DiamondOfTrianglesRefGraph` are canonical fixture graphs used throughout.
- `buildCG` constructs `LazyCallGraph` with `TargetLibraryInfo`.
- `lookupFunction` is a local helper for name-based access.

Dependencies:
- `llvm/Analysis/LazyCallGraph.h` plus IR parsing, verification, and target triple/TLI support.
- Tests exercise many mutation APIs: `insertEdge`, `removeEdge`, `insertIncomingRefEdge`, `switchInternalEdgeToRef`, `switchInternalEdgeToCall`, `removeInternalRefEdges`, `replaceNodeFunction`, `markDeadFunction`, `removeDeadFunctions`, `addSplitFunction`, `addSplitRefRecursiveFunctions`.

Integration role:
- This file is effectively the operational spec for lazy call graph maintenance under IR transforms such as inlining, deletion, splitting, and edge retagging.
- It validates both node-level edges and higher-level SCC / RefSCC ancestry/postorder invariants.

Risks:
- Very stateful tests depend on precise postorder and SCC partitioning; internal algorithmic refactors may require broad expectation updates even if semantics remain valid.
- Some tests mutate live IR and then mutate the graph separately; correctness relies on keeping those steps in sync.
- There are a few debug-only `dbgs()` prints in tests, suggesting difficult-to-debug failure modes.

Study notes:
- Distinguish `Call` edges from `Ref` edges: RefSCCs track reference reachability, SCCs track call cycles within a RefSCC.
- Many mutation APIs preserve object identity for surviving SCC/RefSCCs where possible; tests explicitly check that.
- The split-function tests are especially useful for understanding how newly created functions are integrated after IR outlining/splitting.
