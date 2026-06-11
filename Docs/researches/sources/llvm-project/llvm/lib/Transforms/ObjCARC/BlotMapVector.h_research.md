# Research: sources/llvm-project/llvm/lib/Transforms/ObjCARC/BlotMapVector.h

Source group: `group-006669-9889db2975eb`
Grouped report: `Docs/researches/groups/group-006669-9889db2975eb_research.md`

## `sources/llvm-project/llvm/lib/Transforms/ObjCARC/BlotMapVector.h`
- Purpose: insertion-ordered map/vector hybrid with a non-erasing `blot` operation.
- Important symbols/config: `DenseMap<KeyT,size_t>` indexes into a `std::vector<pair<KeyT,ValueT>>`; `blot` zeroes the stored key and removes the map entry without compacting.
- Dependencies/integration: generic utility for ARC code that needs deterministic iteration without invalidating iterators.
- Risks/study notes: iteration must tolerate tombstones (`KeyT()`); `empty()` assumes `Map.empty()==Vector.empty()`, so blotting leaves the container non-empty by vector size until `clear()`.
