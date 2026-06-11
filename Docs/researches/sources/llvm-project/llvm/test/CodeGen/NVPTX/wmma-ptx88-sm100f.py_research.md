# Research: sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma-ptx88-sm100f.py

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma-ptx88-sm100f.py`
PTX 8.8 / `sm_100f` wrapper around `wmma.main()`. It is one of the family-specific “f” architecture tests; study note is that `wmma.py` treats `f` and `a` suffixes differently via `parseGpuArch` and feature helpers.
