# Research: sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma-ptx90-sm110f.py

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma-ptx90-sm110f.py`
PTX 9.0 wrapper whose filename says `sm110f` but comments and RUN lines use `gpu-arch=110a` / `sm_110a`; that mismatch is the most important visible risk. Functionally it still just imports `wmma` and runs the shared generator.
