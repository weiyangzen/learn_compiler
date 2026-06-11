# Research: sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma-ptx60-sm70.py

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma-ptx60-sm70.py`
Thin test driver for PTX 6.0 on `sm_70`; it delegates all generation to `wmma.main()` and relies on RUN lines to select `M16N16` support while asserting absence of newer geometry/int/MMA/alt-float/ldmatrix features. Its only real dependency is the sibling `wmma.py`; risk is almost entirely in the shared generator, not this wrapper.
