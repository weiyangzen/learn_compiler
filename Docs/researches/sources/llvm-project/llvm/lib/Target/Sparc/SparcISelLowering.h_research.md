# Research: sources/llvm-project/llvm/lib/Target/Sparc/SparcISelLowering.h

Source group: `group-006587-dfc93624ce23`
Grouped report: `Docs/researches/groups/group-006587-dfc93624ce23_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcISelLowering.h`
- Purpose: declaration surface for SPARC target lowering.
- Important symbols/configuration: `SparcTargetLowering` overrides nearly all relevant lowering hooks: operation lowering, call/return/formal-arg lowering, DAG combines, asm constraints, fence insertion, atomic expansion policy, custom inserter expansion, and post-isel instruction adjustment. It also exposes SPARC-specific helpers like `makeAddress()`, `LowerF128Op()`, `LowerF128Compare()`, and `IsEligibleForTailCallOptimization()`.
- Dependencies: `Sparc.h`, `TargetLowering`, generated target types, and `SparcSubtarget`.
- Integration role: this header is the API map for the large `.cpp` implementation and shows which behaviors are target-customized versus inherited from `TargetLowering`.
- Risks: most special cases are only visible in the `.cpp`; the header alone does not reveal which hooks are ABI-critical versus performance-only. Methods like `ReplaceNodeResults`, `emitLeadingFence`, and `emitTrailingFence` are easy to overlook when tracing atomic or legalization behavior.
- Study notes: use this as the index when navigating lowering behavior; it cleanly separates 32-bit and 64-bit call/arg/return entry points.
