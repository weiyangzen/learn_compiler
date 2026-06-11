# Research: sources/llvm-project/llvm/test/Object/AMDGPU/objdump.s

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/Object/AMDGPU/objdump.s`
Purpose: assembly/disassembly golden test for `llvm-objdump` on `amdgcn` code assembled by `llvm-mc` for `-mcpu=tonga`. Important visible symbols are two HSA kernels, `.amd_kernel_code_t` metadata blocks, labeled basic blocks, and expected exact opcode bytes for scalar/vector/flat instructions; integration is assembler output piped directly into `llvm-objdump -d`. Risk/study note: this is encoding-sensitive and will fail on instruction printer formatting changes, address layout shifts, or kernel prologue metadata changes.
