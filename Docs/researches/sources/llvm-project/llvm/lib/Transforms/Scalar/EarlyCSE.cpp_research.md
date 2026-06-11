# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/EarlyCSE.cpp

Source group: `group-006672-98599e678f8f`
Grouped report: `Docs/researches/groups/group-006672-98599e678f8f_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/EarlyCSE.cpp`
- Purpose: performs fast dominator-tree-based common subexpression elimination, trivial dead-store elimination, load/store forwarding, simple call CSE, GEP CSE, and branch/assume-driven conditional value propagation before heavier passes like GVN.
- Important symbols/config: `SimpleValue`, `CallValue`, and `GEPValue` define hash/equality semantics for expression classes; `EarlyCSE` owns scoped hash tables (`AvailableValues`, `AvailableLoads`, `AvailableCalls`, `AvailableGEPs`, `AvailableInvariants`) plus generation-based memory tracking. `ParseMemoryInst` abstracts loads/stores/selected intrinsics. Tunables include `earlycse-mssa-optimization-cap`, `earlycse-debug-hash`, `CSECounter`, and `UseMemorySSA`.
- Dependencies: uses `DominatorTree`, `AssumptionCache`, `InstructionSimplify`, `TargetLibraryInfo`, `TargetTransformInfo`, optional `MemorySSA`/`MemorySSAUpdater`, guard utilities, and extensive IR pattern matching. It also handles masked load/store intrinsics and invariant memory metadata.
- Integration role: foundational scalar simplification pass with both new PM and legacy variants, optionally MemorySSA-aware. It preserves CFG and optionally MemorySSA while aggressively deleting/replacing instructions during a domtree walk.
- Risks: equality and hashing logic is complex because it canonicalizes commutative ops, compares, selects/minmax patterns, convergent calls, and special intrinsics; any mismatch risks wrong-value CSE. Memory correctness hinges on generation tracking plus optional MemorySSA refinement, with explicit conservatism for atomics, volatiles, throwing ops, coroutine-related calls, and invariant scopes.
- Study notes: start with `processNode()`; it is the operational core. The file’s key design idea is “cheap value numbering with scoped tables, plus conservative memory generations, upgraded by MemorySSA when available.”
