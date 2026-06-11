# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/Offloading/Inputs/binary.yaml

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/Offloading/Inputs/binary.yaml`
Purpose: Offload container fixture with multiple members for OpenMP bitcode and cubin images plus one `IMG_None`/`OFK_None` case. Important metadata keys are `triple` and `arch` values like `gfx908`, `gfx90a`, `sm_52`, `sm_70`. Integration role is testing offloading container introspection in tools; risk is mainly schema compatibility.
