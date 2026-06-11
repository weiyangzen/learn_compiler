# Research: sources/llvm-project/llvm/lib/Transforms/Utils/CloneModule.cpp

Source group: `group-006687-57c3fc2f22c2`
Grouped report: `Docs/researches/groups/group-006687-57c3fc2f22c2_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/CloneModule.cpp`
- Purpose: deep clone of an entire `Module`, with optional filtering of which global definitions should be copied as real definitions versus external references.
- Important symbols: `CloneModule(const Module&)`, overloads taking `ValueToValueMapTy` and `ShouldCloneDefinition`, and helper `copyComdat`.
- Dependencies: uses `ValueMapper`/`CloneFunctionInto`, plus core module/global/function/alias/ifunc APIs. The C API entrypoint `LLVMCloneModule` wraps the main routine.
- Integration role: module-level analog of function cloning. It creates placeholder globals/functions/aliases/ifuncs first, then clones function bodies, metadata, alias targets, ifunc resolvers, named metadata, global initializers, and COMDAT state once references can be resolved through `VMap`.
- Risks: cloning order matters. Aliases that are not cloned as definitions must be downgraded into external function/global declarations because aliases cannot model external references directly. The code also requires the source module to be fully materialized.
- Study notes: the `ShouldCloneDefinition` hook is the main policy seam. Functions/globals skipped by policy keep names/types but are converted to external references, while metadata for declarations is still copied explicitly because no body cloning occurs for them.
