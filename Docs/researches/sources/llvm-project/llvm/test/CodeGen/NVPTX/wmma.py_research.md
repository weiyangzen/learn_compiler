# Research: sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma.py

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma.py`
Primary generator for NVPTX WMMA/MMA/LDMATRIX/STMATRIX tests. Core symbols are the type/fragment/model classes (`MMAType`, `MMAFrag`, `MMAOp`), huge `nregs` tables encoding ABI/register packing, feature predicates (`is_*_supported`), and templated emitters for load/store/mma/sparse/block-scale variants; `parseGpuArch` maps suffixes like `a`/`f` into `sm_version` and `full_sm_version`, which drive late-PTX family gating. It integrates directly with wrapper scripts and FileCheck by printing both IR and a generated intrinsic inventory; the main risks are brittle hand-maintained capability matrices, duplicate business rules across predicate functions, and easy-to-miss mismatches between PTX/SM comments, templates, and encoded feature thresholds.
