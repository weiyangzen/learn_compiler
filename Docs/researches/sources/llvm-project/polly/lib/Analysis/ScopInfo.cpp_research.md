# Research: sources/llvm-project/polly/lib/Analysis/ScopInfo.cpp

## Purpose

`ScopInfo.cpp` implements Polly's core in-memory representation of a static control part (SCoP). It turns information detected by `ScopDetection` and assembled by `ScopBuilder` into queryable objects for arrays, memory accesses, statements, assumptions, schedules, and runtime contexts.

The file is not the full SCoP construction pipeline by itself. Its boundary is the representation and service layer: `ScopInfo::getScop()` lazily invokes `ScopBuilder`, while this file owns the resulting `Scop`, `ScopStmt`, `MemoryAccess`, and `ScopArrayInfo` behavior used by dependence analysis, schedule transforms, AST generation, and code generation.

## Important APIs and Data Structures

- `ScopArrayInfo` models one array-like storage object. It stores the base pointer, element type, dimensions as SCEVs and piecewise affine expressions, memory kind, ISL tuple id, and derived base-pointer relationships.
- `MemoryAccess` models a read, must-write, or may-write. It carries original and replacement ISL access relations, invalid domains, element type, base address, reduction type, and scalar/array/PHI memory kind.
- `ScopStmt` models a statement over either a basic block, non-affine region, or synthetic copy statement. It owns a domain, invalid domain, memory access list, instruction list, and lookup maps for value and PHI accesses.
- `Scop` owns the SCoP-wide context, assumed and invalid runtime contexts, defined-behavior context, statement list, schedule tree, parameter ids, array information, alias groups, invariant load equivalence classes, and maps between IR blocks/instructions and statements.
- `ScopInfo` is the analysis-facing cache. `getScop(const Region *)` checks `ScopDetection`, calls `ScopBuilder`, records statistics, and returns the cached `Scop`.

Key public methods visible here include `Scop::getReads()`, `getWrites()`, `getAccesses()`, `getScheduleTree()`, `setScheduleTree()`, `restrictDomains()`, `addAssumption()`, `hasFeasibleRuntimeContext()`, `getPwAff()`, and statement lookup helpers such as `getStmtListFor()` and `getIncomingStmtFor()`.

## Control Flow

The main analysis flow starts at `ScopInfo::getScop()`. If the region has not been requested before and `ScopDetection` says it is a maximal SCoP region, the method creates a `ScopBuilder`, stores its result, updates loop and scalar statistics in stats builds, and returns the model.

Within the model, `ScopArrayInfo` construction allocates a stable ISL id and computes dimension expressions. Array dimensionality and element types can be refined by later accesses through `updateSizes()` and `updateElementType()`.

`MemoryAccess::buildAccessRelation()` creates the relation from statement instances to accessed storage. It handles memory intrinsics, non-affine overapproximations, and affine subscript relations. `updateDimensionality()`, `wrapConstantDimensions()`, `foldAccessRelation()`, and `assumeNoOutOfBound()` then normalize, refine, or add assumptions around that relation.

`ScopStmt::addAccess()` updates both the linear access list and specialized lookup maps for arrays, scalar values, and PHIs. Domain restriction, parameter realignment, printing, and access removal keep statement-local state consistent with SCoP-wide maps.

`Scop` maintains global consistency: it creates parameter ids, aligns all parameter spaces, simplifies contexts, adds parameter bounds, tracks assumptions and restrictions, maintains schedule trees, removes empty or unprofitable statements, and gathers access unions for downstream analyses.

## Dependencies

This file depends heavily on LLVM analysis and IR classes: `ScalarEvolution`, `LoopInfo`, `DominatorTree`, `RegionInfo`, `AliasAnalysis`, `AssumptionCache`, `OptimizationRemarkEmitter`, `Instruction`, `BasicBlock`, `PHINode`, and `DataLayout`.

It also depends on Polly support layers: `ScopBuilder`, `ScopDetection`, `SCEVAffinator`, `SCEVValidator`, `ScopHelper`, `GICHelper`, `ISLTools`, `ISLOStream`, and Polly option/debug infrastructure.

ISL C++ wrappers are central: `isl::set`, `isl::map`, `isl::union_map`, `isl::schedule`, `isl::pw_aff`, `isl::pw_multi_aff`, `isl::space`, `isl::id`, and related value/local-space classes.

## Integration Points

`ScopInfo` feeds most other Polly passes. Dependence analysis consumes statement domains and access relations. Schedule optimizers read and replace the SCoP schedule through `getScheduleTree()` and `setScheduleTree()`. AST generation consumes contexts, alias assumptions, schedules, domains, and memory access summaries. Code generation relies on scalar, PHI, and array access classifications to rebuild LLVM IR.

Optimization remarks are emitted through `Scop::trackAssumption()` using `OptimizationRemarkEmitter`, so assumption decisions made here surface in diagnostic output. LLVM statistics are also updated for discovered SCoPs, assumptions, loop depths, scalar writes, PHI writes, and singleton writes.

The file also encodes JSON/import compatibility expectations through deterministic parameter alignment, especially in `realignParams()` paths.

## Risks

ISL set and map complexity can grow quickly. The file uses limits such as `MaxDisjunctsInDomain`, `MaxDisjunctsInContext`, and `MaxDisjunktsInDefinedBehaviourContext`; changes that bypass these guards can cause compile-time blowups.

Access relation correctness is high risk. Array dimensionality conversion, element-size scaling, folding, and non-affine overapproximation all affect dependence analysis and runtime checks. Incorrect relations can miscompile optimized SCoPs.

Scalar and PHI bookkeeping must stay synchronized between `Scop`, `ScopStmt`, and `MemoryAccess`. Removing or adding accesses without updating all maps can break code generation or leave stale scalar dependences.

The source contains duplicated lines in a few places, such as repeated `dyn_cast<SCEVUnknown>` assignment and repeated coefficient/comment lines. These look accidental but may be harmless in current behavior; any cleanup should be paired with focused tests because the file is central.

Assumption polarity is subtle. `AS_ASSUMPTION` intersects positive context while `AS_RESTRICTION` extends invalid context and subtracts from defined behavior. Reversing signs can turn safe fallback behavior into unsound optimization.

## Test and Build Signals

This file is compiled into the `Polly` pass plugin/object target through `sources/llvm-project/polly/lib/CMakeLists.txt`.

Relevant validation signals include Polly SCoP detection/info tests that check printed contexts, domains, arrays, access relations, assumptions, and statistics. Codegen and dependence tests also indirectly validate this file because they consume its access and schedule model.

Build failures here usually present as Polly library compilation errors. Behavioral regressions commonly appear as changed `-polly-scops` output, invalid runtime checks, dependence-analysis differences, or code generation verifier failures later in the pipeline.
