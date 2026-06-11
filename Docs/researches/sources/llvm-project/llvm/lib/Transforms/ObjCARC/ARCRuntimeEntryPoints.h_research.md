# Research: sources/llvm-project/llvm/lib/Transforms/ObjCARC/ARCRuntimeEntryPoints.h

Source group: `group-006669-9889db2975eb`
Grouped report: `Docs/researches/groups/group-006669-9889db2975eb_research.md`

## `sources/llvm-project/llvm/lib/Transforms/ObjCARC/ARCRuntimeEntryPoints.h`
- Purpose: lazy declaration/cache for Objective-C ARC runtime intrinsics used by ARC transforms.
- Important symbols/config: `ARCRuntimeEntryPointKind` enumerates supported ARC operations; `ARCRuntimeEntryPoints::get` maps them to LLVM ObjC intrinsics via `Intrinsic::getOrInsertDeclaration`.
- Dependencies/integration: requires module initialization through `init(Module*)`; used by ARC optimization/contract passes instead of hardcoding repeated declaration lookups.
- Risks/study notes: this is strictly intrinsic-based, not arbitrary symbol lookup; callers must initialize before use or hit assertions.
