# Research: sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma-ptx63-sm72.py

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma-ptx63-sm72.py`
PTX 6.3 / `sm_72` wrapper around `wmma.main()`. Compared with earlier variants it enables `INT` coverage but still excludes sub-integer WMMA, MMA, double, alt-float, and ldmatrix, so it anchors the feature boundary for integer WMMA introduction.
