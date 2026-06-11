# Research: sources/llvm-project/llvm/lib/Transforms/IPO/ArgumentPromotion.cpp

Source group: `group-006643-4b513e4be458`
Grouped report: `Docs/researches/groups/group-006643-4b513e4be458_research.md`

## `sources/llvm-project/llvm/lib/Transforms/IPO/ArgumentPromotion.cpp`
- Purpose: promotes internal pointer arguments to by-value scalars when uses prove they are read-only or otherwise safely scalarizable, including limited aggregate splitting.
- Important symbols: `findArgParts()` is the main legality analysis over loads/stores/GEPs/recursive calls; `allCallersPassValidPointerForArgument()` and `isArgUnmodifiedByAllCalls()` establish safety for unconditional caller-side loads; `doPromotion()` builds a new function signature/body, rewrites all call sites, reconstructs allocas in the callee, then runs mem2reg; `promoteArguments()` and `ArgumentPromotionPass::run()` integrate with CGSCC/LazyCallGraph.
- Dependencies/integration: uses AA, TTI ABI compatibility checks, dereferenceability/value-tracking queries, ORE, dominator tree, mem2reg, and CGSCC update machinery; this is a canonical IPO scalarization pass that can enable later simplifications and dead-alloca elimination.
- Risks: restricted to local-linkage, non-variadic, non-`inalloca`, non-`musttail`-sensitive functions; recursive cases reject pointer-typed promoted parts; legality is intentionally conservative around volatile/atomic ops, unknown users, overlapping offsets, scalable types, and ABI incompatibility.
- Study notes: the transformation is signature-rewriting, not just local RAUW. The subtle part is safety: promotion introduces unconditional loads in callers, so the pass must prove those loads either already execute in the callee’s entry path or are valid/aligned at every call site.
