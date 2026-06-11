# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXCtorDtorLowering.cpp

Source group: `group-006541-1753b6bdf8ba`
Grouped report: `Docs/researches/groups/group-006541-1753b6bdf8ba_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXCtorDtorLowering.cpp`
- Purpose: lowers `llvm.global_ctors` / `llvm.global_dtors` into NVPTX-compatible globals plus optional init/fini kernels because NVPTX lacks normal ELF-style section semantics.
- Important symbols/configuration: `GlobalStr` (`-nvptx-lower-global-ctor-dtor-id`), `CreateKernels` (`-nvptx-emit-init-fini-kernel`), `createInitOrFiniKernelFunction`, `createInitOrFiniCalls`, `createInitOrFiniGlobals`, `lowerCtorsAndDtors`, `NVPTXCtorDtorLoweringLegacy`, `NVPTXCtorDtorLoweringPass`.
- Dependencies: NVPTX address-space constants, NVVM attributes, LLVM IRBuilder/module utilities, MD5 for semi-unique names, pass manager support.
- Integration role: rewrites ctor/dtor metadata into explicit runtime-visible globals (`__init_array_*`, `__fini_array_*`) and synthetic PTX kernels `nvptx$device$init` / `nvptx$device$fini`.
- Risks: kernel creation is skipped if names already exist; hashing uses source filename unless overridden; destructor traversal is reversed manually; comments note section names are mostly documentary because NVIDIA tooling ignores them.
- Study notes: created globals live in global address space and are appended to `llvm.used`; kernel attrs force single-thread-style launch geometry via `MaxClusterRank=1`, `MaxNTID=1`, and PTX kernel calling convention.
