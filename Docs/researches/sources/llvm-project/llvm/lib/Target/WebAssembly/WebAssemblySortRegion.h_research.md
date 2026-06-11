# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblySortRegion.h

Source group: `group-006608-b4ab72ad5a49`
Grouped report: `Docs/researches/groups/group-006608-b4ab72ad5a49_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblySortRegion.h`
Purpose: declares the region abstraction layer used by WebAssembly CFG sorting and stackification.

Important symbols/configuration:
- Abstract interface `SortRegion`
- Template wrapper `ConcreteSortRegion<T>`
- `SortRegionInfo` holding `MachineLoopInfo`, `WebAssemblyExceptionInfo`, and memoization maps for wrapped regions

Dependencies:
- Forward declarations for `MachineBasicBlock`, `MachineLoop`, `WebAssemblyException`
- Uses `DenseMap`, `ArrayRef`, and `iterator_range`

Integration role:
- Provides a common API over loop and exception regions so downstream passes can reason about structured regions without duplicating logic.
- Caches wrapper objects per underlying region pointer.

Risks:
- `ConcreteSortRegion<T>::isLoop()` defaults to `false`; correctness depends on the explicit specialization in the `.cpp`.
- `blocks()` assumes the wrapped type exposes compatible block iteration returning `ArrayRef<MachineBasicBlock*>`.
- Lifetime of cached keys depends on `MLI`/`WEI` ownership staying valid.

Study notes:
- `SortRegionInfo` is “LoopInfo-like” but for mixed structural regions.
- The public API is intentionally small: smallest containing region + bottom block queries.
