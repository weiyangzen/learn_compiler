# Research: sources/llvm-project/llvm/lib/Transforms/ObjCARC/ObjCARCExpand.cpp

Source group: `group-006669-9889db2975eb`
Grouped report: `Docs/researches/groups/group-006669-9889db2975eb_research.md`

## `sources/llvm-project/llvm/lib/Transforms/ObjCARC/ObjCARCExpand.cpp`
- Purpose: early ARC normalization pass that undoes frontend-emitted “returns argument verbatim” optimizations to simplify later ARC analysis.
- Important symbols/config: `runImpl` scans instructions and for retain/autorelease family calls replaces all uses with the original argument.
- Dependencies/integration: guarded by `EnableARCOpts` and `ModuleHasARC`; preserves CFG analyses because it only rewrites SSA uses.
- Risks/study notes: this intentionally defers the low-level optimization until the contract pass; it only rewrites uses and does not delete the ARC calls here, so later passes must clean up redundant instructions.
