# Research: sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma-ptx65-sm75.py

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma-ptx65-sm75.py`
PTX 6.5 / `sm_75+` WMMA driver; check prefixes enable `INT`, `SUBINT`, `MMA`, `PTX65MMA`, and `PTX65LDMATRIX`. It is the first wrapper expecting `ldmatrix.sync.aligned` coverage, so it ties generator feature predicates to both PTX version and SM floor.
