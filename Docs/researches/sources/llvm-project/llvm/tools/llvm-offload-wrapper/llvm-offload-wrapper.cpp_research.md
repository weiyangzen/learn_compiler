# Research: sources/llvm-project/llvm/tools/llvm-offload-wrapper/llvm-offload-wrapper.cpp

Source group: `group-007209-cde532ee582c`
Grouped report: `Docs/researches/groups/group-007209-cde532ee582c_research.md`

## `sources/llvm-project/llvm/tools/llvm-offload-wrapper/llvm-offload-wrapper.cpp`
- Generates an LLVM IR/bitcode module that registers offload device binaries with the runtime. It wraps OpenMP, CUDA, HIP, and partially SYCL images into runtime-facing IR.
- Important symbols: CLI opts `Kind`, `OutputFile`, `InputFiles`, `TheTriple`; core routine `wrapImages`; `main` loads all buffers, validates kind/input count, and writes bitcode.
- Dependencies: `llvm::offloading::{wrapOpenMPBinaries, wrapCudaBinary, wrapHIPBinary, wrapSYCLBinaries, getOffloadEntryArray}`, `OffloadKind`, `LLVMContext`, `Module`, and `WriteBitcodeToFile`.
- Integration role: bridges raw device images and host-side linking by creating a wrapper module with the target triple set to the requested host triple.
- Risks / study notes: CUDA/HIP paths explicitly require a single input buffer. The CLI only exposes `openmp`, `cuda`, and `hip`, but the switch includes `OFK_SYCL`; that path is unreachable from visible option parsing.
