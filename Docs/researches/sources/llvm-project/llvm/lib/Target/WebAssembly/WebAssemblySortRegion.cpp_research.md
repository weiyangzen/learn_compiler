# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblySortRegion.cpp

Source group: `group-006608-b4ab72ad5a49`
Grouped report: `Docs/researches/groups/group-006608-b4ab72ad5a49_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblySortRegion.cpp`
Purpose: implementation of region queries used by CFG sorting/stackification, abstracting over both loops and WebAssembly exception regions.

Important symbols/configuration:
- Explicit specialization `ConcreteSortRegion<MachineLoop>::isLoop() -> true`
- `SortRegionInfo::getRegionFor`
- `SortRegionInfo::getBottom` overloads for `SortRegion`, `MachineLoop`, and `WebAssemblyException`

Dependencies:
- `MachineLoopInfo` and `WebAssemblyExceptionInfo`
- Uses header dominance relationships implicitly through `contains`/region header rules, not explicit dominator queries here

Integration role:
- Chooses the smallest containing structural region for an MBB.
- Computes a “bottom” block for discontiguous regions, supporting CFG ordering and later structured control-flow emission.

Risks:
- Region nesting logic is subtle: exceptions may contain loop headers, but `MachineLoop` membership is not equivalent to dominance closure.
- `getBottom(const MachineLoop*)` compensates for `MachineLoop` not containing all dominated blocks by recursively consulting exception regions on EH pads; this is easy to regress.
- Relies on stable `MachineBasicBlock::getNumber()` ordering semantics.

Study notes:
- The comments document a key invariant: subregion relationships are judged by header domination, not container block lists alone.
- The loop/exception asymmetry is central to understanding WebAssembly CFG stackification behavior.
