# Research: sources/llvm-project/llvm/tools/llvm-mca/Views/BottleneckAnalysis.cpp

Source group: `group-007206-f384fe9a3611`
Grouped report: `Docs/researches/groups/group-007206-f384fe9a3611_research.md`

## `sources/llvm-project/llvm/tools/llvm-mca/Views/BottleneckAnalysis.cpp`
- Purpose: implements llvm-mca’s bottleneck report by tracking backend pressure causes, building a dependency graph, ranking dependency/resource edges by cycle cost, and printing/serializing the resulting hot path.
- Important symbols: `PressureTracker` maps proc-resource masks to units/users, records per-instruction pressure (`IPI`), and accumulates `ResourcePressureDistribution`; `DependencyGraph` stores `DGNode`/`DependencyEdge`, prunes low-frequency resource edges (`<=10%` of iterations kept only if above threshold), propagates longest-path cost, and reconstructs the critical sequence; `BottleneckAnalysis` converts runtime events into register/memory/resource edges and summary counters (`BPI`).
- Dependencies: relies on `MCSchedModel`, `MCProcResourceDesc`, `HWInstructionEvent`, `HWPressureEvent`, `HWInstructionIssuedEvent`, `Instruction`, `CriticalDependency`, and support helpers like `computeProcResourceMasks()` / `getResourceStateIndex()`.
- Integration role: this is an event-driven `InstructionView`; it is fed by the pipeline simulation, finalized on the last simulated instruction, then exposed via textual report and `toJSON()`.
- Risks: heavy dependence on event ordering and on the graph remaining acyclic; loop-carried deps are expanded by triplicating source-space indices, so wrong source-index math would corrupt analysis. `SeenStallCycles` gates output, so pressure without stall events produces “no bottlenecks discovered”.
- Study notes: resource-edge cost is `resource use cycles + 2 * resource-pressure cycles`; register/memory edge cost adds base dependency cycles plus doubled pressure cycles, so pressure amplifies already-latent dependencies.
