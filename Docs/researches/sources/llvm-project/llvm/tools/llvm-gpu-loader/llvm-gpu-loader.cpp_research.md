# Research: sources/llvm-project/llvm/tools/llvm-gpu-loader/llvm-gpu-loader.cpp

Source group: `group-007203-28c94fbe98dd`
Grouped report: `Docs/researches/groups/group-007203-28c94fbe98dd_research.md`

## `sources/llvm-project/llvm/tools/llvm-gpu-loader/llvm-gpu-loader.cpp`
- Purpose: launches a GPU executable using the dynamically loaded LLVM offload API, emulating a normal process-style entry flow with `_begin`, `_start`, and `_end` kernels.
- Important symbols/configuration: CLI options for thread/block dimensions and target file/args; helper structs `BeginArgs`, `StartArgs`, `EndArgs`; helpers `copyArgumentVector`, `copyEnvironment`, `findDevice`, `getHostDevice`, `launchKernel`; ELF machine detection chooses CUDA vs AMDGPU backend filtering.
- Dependencies: `llvm-gpu-loader.h` offload API, LLVM object/ELF utilities, memory buffers, command-line parsing, and host/device memory copies through the offload runtime.
- Integration role: runtime bridge between a compiled GPU binary and a selected offload platform/device, including argc/argv/envp marshalling and return-code retrieval.
- Risks: assumes specific kernel symbol names exist; memory allocated with `OL_ALLOC_TYPE_HOST` is treated as directly writable from host code; backend detection only handles ELF/CUDA/AMDGPU explicitly and otherwise falls back to runtime device validation.
- Study notes: launch dimensions are minimal for `_begin`/`_end` and user-configured only for `_start`; the tool intentionally resembles a userspace loader more than a compiler utility.
