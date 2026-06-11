# Research: sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma-ptx61-sm70.py

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma-ptx61-sm70.py`
Same wrapper pattern as other WMMA entrypoints, but configured for PTX 6.1 on `sm_70`. The important integration detail is the `EXTGEOM` check prefix, which turns on extended WMMA geometries while still excluding ints, sub-ints, MMA, doubles, alt-float, and ldmatrix.
