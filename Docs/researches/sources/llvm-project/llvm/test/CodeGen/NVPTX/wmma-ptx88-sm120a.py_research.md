# Research: sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma-ptx88-sm120a.py

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma-ptx88-sm120a.py`
PTX 8.8 / `sm_120a` wrapper with standard llc and ptxas validation. Integration detail is that `gpu-arch=120a` feeds `parseGpuArch`, producing both an SM family value and an arch-accel flavor bit used by later sparse/block-scale predicates.
