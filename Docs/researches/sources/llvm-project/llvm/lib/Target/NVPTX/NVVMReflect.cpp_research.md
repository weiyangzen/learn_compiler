# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVVMReflect.cpp

Source group: `group-006544-180bf127c878`
Grouped report: `Docs/researches/groups/group-006544-180bf127c878_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVVMReflect.cpp`
- Purpose: module pass that replaces `__nvvm_reflect`, `__nvvm_reflect_ocl`, and `llvm.nvvm.reflect` calls with concrete integers for NVVM-style conditional compilation.
- Important symbols: `NVVMReflect::ReflectMap`, `populateReflectMap`, `handleReflectFunction`, `foldReflectCall`, CLI flags `-nvvm-reflect-enable` and `-nvvm-reflect-add`.
- Dependencies: LLVM constant folding utilities, module flags, intrinsic naming, and pass infrastructure. It recognizes `__CUDA_ARCH` from constructor `SmVersion * 10` and `__CUDA_FTZ` from `"nvvm-reflect-ftz"` module metadata.
- Integration: the pass rewrites IR before later scalar optimizations; `foldReflectCall` aggressively replaces dependent instructions and folds terminators to maximize dead-code elimination.
- Risks: `runOnModule` initializes `Changed = true`, so when reflection is enabled it reports modification even if nothing was rewritten; that over-invalidates analyses. Malformed reflect calls trigger `report_fatal_error` rather than graceful rejection.
- Study notes: unknown reflect keys intentionally become `0`, and command-line key/value pairs override both module metadata and the default SM-derived arch value.
