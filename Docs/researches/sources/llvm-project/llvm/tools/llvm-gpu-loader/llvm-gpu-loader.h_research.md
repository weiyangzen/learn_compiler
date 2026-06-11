# Research: sources/llvm-project/llvm/tools/llvm-gpu-loader/llvm-gpu-loader.h

Source group: `group-007203-28c94fbe98dd`
Grouped report: `Docs/researches/groups/group-007203-28c94fbe98dd_research.md`

## `sources/llvm-project/llvm/tools/llvm-gpu-loader/llvm-gpu-loader.h`
- Purpose: declares a minimal C ABI shim for the LLVM offload runtime and loads it dynamically from `libLLVMOffload.so`.
- Important symbols: opaque handle typedefs, enum/type definitions mirroring runtime ABI, global function-pointer declarations like `olInit`, `olLaunchKernel`, `olMemcpy`, and `loadLLVMOffload()`.
- Dependencies: LLVM `DynamicLibrary` and `Error`.
- Integration role: decouples `llvm-gpu-loader` from link-time availability of the offload runtime.
- Risks: global function pointers are mutable process-wide state; library name is hardcoded to `libLLVMOffload.so`; symbol resolution failures are fatal to initialization.
- Study notes: the `DYNAMIC_INIT` macro resolves every required symbol eagerly, which keeps later call sites simple.
