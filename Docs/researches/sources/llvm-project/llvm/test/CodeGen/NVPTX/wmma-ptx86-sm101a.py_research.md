# Research: sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma-ptx86-sm101a.py

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma-ptx86-sm101a.py`
Same structure as the `sm_100a` variant, but parameterized for `sm_101a`; it checks that the same PTX 8.6 matrix forms remain available on the adjacent architecture. Useful study note: the generator distinguishes “arch accel” and “family specific” features using suffixed SM encodings.
