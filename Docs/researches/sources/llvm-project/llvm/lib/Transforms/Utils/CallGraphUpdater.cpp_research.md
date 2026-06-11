# Research: sources/llvm-project/llvm/lib/Transforms/Utils/CallGraphUpdater.cpp

Source group: `group-006687-57c3fc2f22c2`
Grouped report: `Docs/researches/groups/group-006687-57c3fc2f22c2_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/CallGraphUpdater.cpp`
- Purpose: helper for updating call-graph state when transforms delete, replace, or outline functions, abstracting over “new” `LazyCallGraph` usage and the no-callgraph case.
- Important symbols: `CallGraphUpdater::finalize`, `reanalyzeFunction`, `registerOutlinedFunction`, `removeFunction`, `replaceFunctionWith`. Internal state referenced here includes `DeadFunctions`, `DeadFunctionsInComdats`, `ReplacedFunctions`, `LCG`, `FAM`, `AM`, `UR`, and `SCC`.
- Dependencies: uses `ValueAsMetadata::handleDeletion`, `PoisonValue`, `ModuleUtils::filterDeadComdatFunctions`, lazy call graph APIs, and analysis manager clearing/update hooks.
- Integration role: lets higher-level transforms defer actual deletion and preserve call-graph consistency, especially under CGSCC infrastructure where dead functions may need to remain until the traversal finishes.
- Risks: function teardown is delicate. Metadata uses are specially handled to avoid poisoning metadata operands; COMDAT members are filtered before deletion; replaced functions must not be double-processed as dead nodes in the lazy call graph.
- Study notes: `removeFunction` does not erase immediately; it drops the body, externalizes linkage, and queues cleanup. `finalize` is the point that either marks functions dead in `LCG` or physically erases them when no CGSCC-managed graph is active.
