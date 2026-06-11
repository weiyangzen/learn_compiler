# Research: sources/llvm-project/llvm/lib/Transforms/Utils/DeclareRuntimeLibcalls.cpp

Source group: `group-006688-74210b2df8a4`
Grouped report: `Docs/researches/groups/group-006688-74210b2df8a4_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/DeclareRuntimeLibcalls.cpp`
- Purpose: declares all target-available runtime libcalls in a module using `RuntimeLibraryAnalysis`.
- Important symbols: `DeclareRuntimeLibcallsPass::run`, `mergeAttributes`.
- Key behavior: iterates `RTLIB::libcall_impls()`, checks availability, queries type/attributes/calling convention, creates declarations with `getOrInsertFunction`, and merges inferred attrs into existing declarations when types match. Fallback type is `void (...)` if the target info lacks a precise type.
- Dependencies: relies on `RuntimeLibcallInfo`, `RuntimeLibraryAnalysis`, `DataLayout`, and `Triple`.
- Integration role: establishes canonical runtime callee declarations for later lowering/expansion passes and target-specific codegen paths.
- Risks: note the `TODO`: if the existing declaration type differs, the pass does not fix it beyond insertion; mismatched preexisting prototypes can limit attribute/calling-convention refinement.
- Study notes: `mergeAttributes` is additive across function, return, and parameter attrs; it preserves existing attrs while merging target-provided ones.
