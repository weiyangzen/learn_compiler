# Research: sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma-ptx78-sm90.py

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma-ptx78-sm90.py`
Minimal wrapper for PTX 7.8 on `sm_90`; unlike older wrappers it only checks `PTX78STMATRIX-DAG`, reflecting that this variant is mainly about `stmatrix` support. Dependency is still `wmma.main()`, but the check surface is intentionally narrow.
