# Research: sources/llvm-project/llvm/lib/Transforms/IPO/Attributor.cpp

Source group: `group-006644-88885d9d29b3`
Grouped report: `Docs/researches/groups/group-006644-88885d9d29b3_research.md`

## `sources/llvm-project/llvm/lib/Transforms/IPO/Attributor.cpp`

Implements LLVM’s interprocedural Attributor pass engine: it seeds abstract attributes (AAs), runs fixpoint iteration over dependency-tracked analyses, manifests deduced IR attributes/rewrites, and then performs cleanup such as dead code/function deletion, signature rewrites, wrapper creation, and call graph maintenance. This is the orchestration layer behind module/CGSCC `AttributorPass` and “light” variants, not the concrete attribute logic itself.

Important symbols and configuration:
- Global `cl::opt` flags control iteration budget and behavior: `SetFixpointIterations`, `MaxSpecializationPerCB`, `AnnotateDeclarationCallSites`, `EnableHeapToStack`, `AllowShallowWrappers`, `AllowDeepWrapper`, `EnableCallSiteSpecific`, `SimplifyAllLoads`, `CloseWorldAssumption`, plus debug graph/seed filters.
- `ChangeStatus` bitwise operators define the pass-local changed/unchanged lattice.
- `AA::*` helpers encode reusable reasoning: GPU address-space classification, `isNoSyncInst`, dynamic uniqueness, initial global/allocation value recovery, scope/position validity, simplified value merging, load/store copy tracing, reachability, thread-local/barrier checks, and readnone/readonly queries.
- `IRPosition` and `SubsumingPositionIterator` are central address models for “where” an attribute applies: function, returned, argument, call site, call-site arg/return, plus callback-aware argument association.
- `Attributor` methods manage the pipeline: `identifyDefaultAbstractAttributes`, `runTillFixpoint`, `manifestAttributes`, `cleanupIR`, `rewriteFunctionSignatures`, dependence recording, liveness queries, use/callsite/instruction traversal, constant/simplified-value lookup.
- `InformationCache` preindexes per-function instructions (`OpcodeInstMap`, `RWInsts`), assume-derived knowledge, kernel/musttail/inlineability facts.
- `AADepGraph` exposes AA dependencies for printing/viewing/dot dumping.
- Entry points: `runAttributorOnFunctions`, `runAttributorLightOnFunctions`, and the new-PM pass wrappers for module/CGSCC execution.

Dependencies and integration role:
- Sits at the center of LLVM IPO attribute deduction and depends heavily on LLVM IR, analyses, and transform utilities: alias/memory analyses, dominator trees, must-execute, inline viability, call graph updater, cloning, CFG simplification, dead code deletion, verifier, graph writer.
- Integrates with many AA subclasses declared elsewhere (`AAIsDead`, `AAMemoryBehavior`, `AAPotentialValues`, `AAUnderlyingObjects`, `AACallEdges`, etc.) via `getAAFor`/`getOrCreateAAFor`; this file defines the scheduling/dependence semantics those AAs rely on.
- Cleanup and rewrite stages interact with call graph maintenance (`CallGraphUpdater`), analysis invalidation, function reanalysis, and optional SCC/module deletion behavior. The “light” pass narrows allowed AAs and disables liveness/deletion for cheaper inference.

Key risks / tricky behavior:
- Fixpoint soundness depends on correct dependence registration (`recordDependence` / `rememberDependences`) and on pessimizing timed-out attributes after iteration cutoff.
- Many helpers deliberately return conservative failure (`false`/`nullptr`/`nullopt`) when exactness is unclear; callers must distinguish “unknown” from “safe”.
- Signature rewriting is tightly constrained: no varargs, no complex ABI attrs (`nest`, `sret`, `inalloca`, `preallocated`), no musttail/callback mismatches, exact call-site shape required.
- Cleanup mutates IR aggressively: RAUW, terminator folding, invoke-to-call lowering, dead block detachment, function deletion/internalization. Bugs here can invalidate SSA, debug info, or call graph state.
- Callback-aware argument mapping and call-site-specific context propagation are subtle; incorrect handling can misattribute facts interprocedurally.
- GPU/thread-local and barrier logic is target/address-space sensitive and assumes target triple/address-space conventions are correct.

Study notes:
- Read this file as three layers: utility predicates (`AA::*`), pass engine (`Attributor`/`InformationCache`), then pass-manager glue.
- The core control flow is `identifyDefaultAbstractAttributes` -> `runTillFixpoint` -> `manifestAttributes` -> `cleanupIR`.
- To understand any concrete attribute, track how it is seeded here, how it registers dependences during `update`, and whether it manifests IR attrs, code changes, or signature rewrites.
- The most important extension points are simplification callbacks, virtual use callbacks, call-site traversal helpers, and argument replacement registration.
