# Research: sources/llvm-project/offload/plugins-nextgen/cuda/dynamic_cuda/cuda.cpp

## Purpose
This file implements the dynamic CUDA driver shim used when the CUDA plugin is built for `dlopen` rather than direct linkage. It resolves the subset of CUDA driver API symbols needed by the plugin at runtime and forwards calls through generated wrapper pointers.

## Important APIs/data structures
- `DLWRAP_INITIALIZE`, `DLWRAP_INTERNAL`, `DLWRAP`, and `DLWRAP_FINALIZE` generate storage and wrappers for CUDA driver symbols.
- Wrapped APIs include device/context management, module/function lookup, kernel launch, streams, events, memory allocation/copy/fill/free, peer access, context limits, and virtual memory management.
- `checkForCUDA` opens `DYNAMIC_CUDA_PATH` with `llvm::sys::DynamicLibrary::getPermanentLibrary`.
- `TryFirst` maps selected legacy CUDA names to preferred `_v2` driver symbols.
- `cuInit` performs symbol resolution, reports `CUDA_ERROR_INVALID_HANDLE` on failure, and forwards to `dlwrap_cuInit`.

## Control flow
The first call to this shim's `cuInit` calls `checkForCUDA`. `checkForCUDA` loads the CUDA driver shared library, iterates all generated wrapper entries, tries a `_v2` symbol first for selected APIs, falls back to the nominal symbol name, stores resolved addresses into wrapper pointer slots, and returns false on the first missing symbol. If all symbols are found, `cuInit` calls the real CUDA `cuInit`.

## Dependencies
The file depends on `llvm/Support/DynamicLibrary.h`, shared debug output, `DLWrap.h`, and the local `cuda.h` declarations. It uses `DYNAMIC_CUDA_PATH` to select the library path, defaulting to `libcuda.so`.

## Integration points
`cuda/CMakeLists.txt` compiles this file and adds its include directory when direct CUDA driver linkage is not used. CUDA plugin source can include `cuda.h` and call CUDA driver APIs normally; the dynamic shim supplies the definitions and late-bound function pointers.

## Risks
`cuInit` is documented here as called exactly once from CUDA `rtl.cpp` in a global constructor, so this implementation does not attempt repeated or concurrent initialization. The shim requires every wrapped symbol to exist in the loaded driver, including newer virtual-memory APIs; this can reject older drivers even if a particular run would not use those APIs. The permanent library handle is intentionally not unloaded. Debug messages are the main visibility into which symbols were resolved.

## Test/build signals
Build signals include compiling the CUDA plugin without CUDA toolkit headers/libraries by relying on local declarations. Runtime tests should cover successful `cuInit` with a real driver, failure when `libcuda.so` is absent, failure on missing symbols, `_v2` symbol preference, and subsequent CUDA API calls through the wrapper table.
