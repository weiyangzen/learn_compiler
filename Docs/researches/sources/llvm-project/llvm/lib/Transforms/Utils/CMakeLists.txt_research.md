# Research: sources/llvm-project/llvm/lib/Transforms/Utils/CMakeLists.txt

Source group: `group-006687-57c3fc2f22c2`
Grouped report: `Docs/researches/groups/group-006687-57c3fc2f22c2_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/CMakeLists.txt`
- Purpose: build manifest for the `LLVMTransformUtils` component library.
- Important configuration: registers this directory’s `.cpp` files, including `BuildLibCalls.cpp`, `BypassSlowDivision.cpp`, cloning utilities, CFG helpers, loop utilities, libcall simplification support, and many other transform helpers.
- Dependencies: `DEPENDS intrinsics_gen`; `LINK_COMPONENTS` are `Analysis`, `Core`, `ProfileData`, `Support`, and `TargetParser`. `ADDITIONAL_HEADER_DIRS` expose both `llvm/Transforms` and `llvm/Transforms/Utils`.
- Integration role: this is the aggregation point that determines which utility implementations become part of the reusable transforms support library.
- Risks: if a utility source is missing here, it will not be built into `LLVMTransformUtils`; link-component drift can also surface as unresolved symbols or accidental layering violations.
- Study notes: useful as a subsystem map. The file shows `BuildLibCalls` and `BypassSlowDivision` belong to a broad, shared transforms-utility layer rather than to a single optimization pass.
