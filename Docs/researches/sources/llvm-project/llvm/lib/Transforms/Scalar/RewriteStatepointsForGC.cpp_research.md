# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/RewriteStatepointsForGC.cpp

Source group: `group-006682-e91d2e01fe82`
Grouped report: `Docs/researches/groups/group-006682-e91d2e01fe82_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/RewriteStatepointsForGC.cpp`
- Purpose: rewrites GC-relevant calls/invokes into explicit `gc.statepoint` form and makes relocation of managed pointers explicit with `gc.relocate`/`gc.result`, while repairing IR attributes/metadata that are no longer valid under moving-GC semantics.

- Important symbols/configuration:
  - Top-level control: `RewriteStatepointsForGC::run(Module&, ...)`, `runOnFunction`, `shouldRewriteStatepointsIn`, `findGCStrategy`.
  - Core data structures:
    - `GCPtrLivenessData`: block-local kill/live/live-in/live-out sets.
    - `PartiallyConstructedSafepointRecord`: per-statepoint liveset, emitted token, unwind token, rematerialized values.
    - `DefiningValueMapTy`, `IsKnownBaseMapTy`, `PointerToBaseTy`: caches for base-pointer inference.
    - `BDVState`: lattice state (`Unknown`, `Base`, `Conflict`) for base-defining-value propagation through PHI/select/vector merge shapes.
  - Key phases/functions:
    - `computeLiveInValues`, `findLiveSetAtInst`: sparse-ish block dataflow liveness for GC pointers.
    - `findBaseDefiningValue`, `findBasePointer`, `findBasePointers`: infer actual base pointers from derived pointers, including insertion of synthetic base PHIs/selects/shuffles when needed.
    - `findRematerializationCandidates`, `rematerializeLiveValuesAtUses`, `rematerializeLiveValues`: avoid relocating cheap derived pointers by recomputing them.
    - `makeStatepointExplicitImpl`, `CreateGCRelocates`: emit `gc.statepoint`, `gc.result`, `gc.relocate`.
    - `relocationViaAlloca`: rewrites uses through allocas and then re-promotes with `PromoteMemToReg`.
    - `stripNonValidData`, `stripNonValidAttributesFromPrototype`, `stripNonValidDataFromBody`: remove dereferenceability/noalias/invariant assumptions invalidated by statepoints.
  - Tunables:
    - `spp-print-liveset`, `spp-print-liveset-size`, `spp-print-base-pointers`
    - `spp-rematerialization-threshold`
    - `rs4gc-clobber-non-live`
    - `rs4gc-allow-statepoint-with-no-deopt-info`
    - `rs4gc-remat-derived-at-uses`

- Dependencies:
  - Strong dependence on `DominatorTree`, `TargetTransformInfo`, `TargetLibraryInfo`, `GCStrategy`, `BasicBlockUtils`, `Local.h`, and `PromoteMemToReg`.
  - Uses LLVM GC intrinsics and operand bundles (`deopt`, `gc_transition`) directly.
  - Requires metadata/attribute hygiene because the pass changes the memory model assumptions seen by later optimizers.

- Integration role:
  - Module pass that iterates functions, only rewriting those whose GC strategy reports `useRS4GC()`.
  - Bridges frontend/IR GC semantics to explicit backend-lowerable IR by turning implicit relocation across safepoints into explicit SSA values.
  - Handles special lowering for `llvm.experimental.deoptimize` and atomic memmove/memcpy intrinsics under GC.

- Risks:
  - This is highly invariant-heavy and assertion-driven; unsupported forms include repeated statepoint insertion, `gcroot`, certain landingpad cases, and unsupported pointer shape transitions.
  - Correctness depends on several multi-step fixups: recomputing liveness after base insertion, deferred RAUW/deletion, and stripping attributes/metadata afterward.
  - The alloca-based relocation repair is robust but expensive and nontrivial.
  - Base-pointer inference across vector/scalar mixes is complicated; there is explicit workaround code for problematic GEP/vector cases.

- Study notes:
  - The pass is easiest to understand as: identify live GC values, infer/live their bases, optionally rematerialize cheap derived values, emit explicit safepoint IR, then repair all downstream uses through relocated SSA.
  - The `BDVState` lattice and conflict-node cloning are the conceptual center of base-pointer synthesis.
  - The final metadata stripping is not cleanup polish; it is required for semantic correctness after statepoints “may touch/free the whole heap”.
