# Research: sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma-ptx63-sm75.py

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma-ptx63-sm75.py`
PTX 6.3 / `sm_75` wrapper enabling both `INT` and `SUBINT` check prefixes. Its role is to validate the architecture threshold where sub-integer WMMA forms become legal; dependency and risk remain concentrated in `wmma.py`.
