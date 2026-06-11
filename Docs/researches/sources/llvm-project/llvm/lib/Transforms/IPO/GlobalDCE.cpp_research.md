# Research: sources/llvm-project/llvm/lib/Transforms/IPO/GlobalDCE.cpp

Source group: `group-006646-2f73ac999a57`
Grouped report: `Docs/researches/groups/group-006646-2f73ac999a57_research.md`

## `sources/llvm-project/llvm/lib/Transforms/IPO/GlobalDCE.cpp`
Purpose: Aggressive module-level dead global elimination. It computes a liveness graph over functions, globals, aliases, and ifuncs, propagates from obviously live roots, then removes everything unreachable. It also supports virtual function elimination when vtable/type metadata is precise enough.

Important symbols/configuration:
- `GlobalDCELegacyPass` wraps `GlobalDCEPass` for the legacy PM.
- `ClEnableVFE` enables virtual function elimination support.
- `ComputeDependencies` walks from constants/instructions/users to owning `GlobalValue`s, caching constant-expression dependency expansion.
- `UpdateGVDependencies` builds reverse dependency edges in `GVDependencies`.
- `MarkLive` marks a global alive and recursively marks same-COMDAT members alive.
- `ScanVTables`, `ScanTypeCheckedLoadIntrinsics`, `ScanVTableLoad`, and `AddVirtualFunctionDependencies` derive vtable-to-virtual-function reachability using `type` metadata and `llvm.type.checked.load*` intrinsics.
- `run()` removes empty global ctors, seeds liveness from non-discardable definitions, propagates reachability, then clears initializers/bodies/aliasees/resolvers before erasing dead globals.

Dependencies:
- Uses IR metadata (`MD_type`, module flags), ctor utilities, `TypeMetadataUtils` helpers like `getPointerAtOffset`, `replaceRelativePointerUsersWithZero`, and `GlobalStatus`/linkage queries.
- COMDAT handling is important: liveness is group-based, not per-member only.

Integration role:
- Late IPO cleanup pass that shrinks IR after other IPO/linkage transformations.
- VFE integration lets type metadata and devirtualization-related intrinsics refine dependency precision beyond plain initializer/use scanning.

Risks:
- VFE is only safe when metadata and checked-load coverage are complete; the pass explicitly disables or degrades precision when that guarantee is weak.
- Dependency discovery is user-based and conservative around constants; odd IR patterns may keep things alive.
- Dead virtual functions may still be referenced by vtables, so the pass nulls or zeroes users before erasure; relative-pointer handling is especially ABI-sensitive.
- COMDAT semantics must remain consistent; partial deletion would be incorrect.

Study notes:
- The algorithm is straightforward once viewed as reverse reachability: compute “who keeps whom alive,” then flood from obvious roots.
- The vtable/type-metadata path is the most specialized logic; the rest is generic global reachability plus staged teardown.
- `Changed` is driven only by actual erasure/ctor cleanup, not just dependency analysis.
