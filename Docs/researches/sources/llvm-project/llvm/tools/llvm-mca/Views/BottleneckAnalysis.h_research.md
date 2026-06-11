# Research: sources/llvm-project/llvm/tools/llvm-mca/Views/BottleneckAnalysis.h

Source group: `group-007206-f384fe9a3611`
Grouped report: `Docs/researches/groups/group-007206-f384fe9a3611_research.md`

## `sources/llvm-project/llvm/tools/llvm-mca/Views/BottleneckAnalysis.h`
- Purpose: declares the bottleneck-analysis view and the two internal engines it uses: `PressureTracker` and `DependencyGraph`.
- Important symbols: `PressureTracker::ResourcePressureDistribution`, `ProcResID2Mask`, `ResIdx2ProcResID`, `ResourceUsers`, and `IPI`; `DependencyEdge::DependencyType` distinguishes register, memory, and resource edges; `DependencyGraph::finalizeGraph()` runs pruning and cost propagation; `BottleneckAnalysis::BackPressureInfo` records cycle-class totals.
- Dependencies: built on `InstructionView`, `DenseMap`, `SmallVector`, `MCInstPrinter`, `MCSchedule`, and llvm-mca event types from `View.h`/instruction classes.
- Integration role: defines the public event hooks (`onCycleEnd`, `onEvent`) that the pipeline printer uses when this view is enabled.
- Risks: `InstructionPressureInfo` members have no in-class initializers, so correctness depends on `DenseMap::try_emplace(IID)` value-initializing them to zero. Graph size is hardcoded to `S.size() * 3`, matching the loop-carried expansion scheme in the `.cpp`.
- Study notes: header comments explain the design intent well: criticality is latency plus contributed backpressure, and loop-carried deps are expanded into past/current/future slices to keep the graph DAG-shaped.
