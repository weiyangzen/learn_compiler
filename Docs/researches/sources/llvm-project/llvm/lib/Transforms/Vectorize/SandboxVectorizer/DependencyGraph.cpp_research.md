# Research: sources/llvm-project/llvm/lib/Transforms/Vectorize/SandboxVectorizer/DependencyGraph.cpp

Source group: `group-006699-2d1d9ebd02ee`
Grouped report: `Docs/researches/groups/group-006699-2d1d9ebd02ee_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/SandboxVectorizer/DependencyGraph.cpp`
- Purpose: implements SandboxVectorizer’s dependency DAG maintenance, including predecessor iteration, memory-dependence chain construction, alias-based dep checks, and incremental updates for IR edits.
- Important symbols: `PredIterator` merges def-use operands with `MemDGNode::MemPreds`; `DGNode::setSchedBundle`/destructor keep bundle membership consistent; `MemDGNodeIntervalBuilder` maps `Interval<Instruction>` to memory-node subranges; `DependencyGraph::extend`, `scanAndAddDeps`, `setDefUseUnscheduledSuccs`, and the `notify*` callbacks are the core mutators.
- Dependencies/configuration: relies on SandboxIR `Instruction` ordering (`comesBefore`, `getNextNode`, `getPrevNode`), `Utils::memoryLocationGetOrNone`, `aliasAnalysisGetModRefInfo`, `BatchAA`, `Interval`, and scheduler-facing node state such as `UnscheduledSuccs`/`Scheduled`.
- Integration role: this is the scheduler’s backing graph; it models def-use edges cheaply, adds memory edges only for `MemDGNode`s, and reacts to instruction creation/move/erase/use-rewrite so scheduling legality can survive transformations.
- Risks/study notes: many paths are intentionally limited to same-BB motion and partial interval extension; control deps from PHIs/terminators are omitted from the DAG and deferred to scheduler ordering; ordered memory ops conservatively force `ModRef`; several TODOs call out compile-time and legality gaps, so this file is central for correctness/perf tradeoffs.
