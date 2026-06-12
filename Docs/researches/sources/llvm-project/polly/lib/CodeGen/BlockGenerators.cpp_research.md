# Research: sources/llvm-project/polly/lib/CodeGen/BlockGenerators.cpp

## Purpose

`BlockGenerators.cpp` implements statement-level LLVM IR generation for Polly. It copies original basic blocks or non-affine regions into the optimized SCoP path, remaps scalar values, emits array loads/stores from ISL-generated access expressions, handles scalar demotion through allocas, and repairs dominance/control-flow details for copied regions.

The file contains `BlockGenerator` for block statements and `RegionGenerator` for region statements. It is used by higher-level ISL node generation to materialize each scheduled SCoP statement.

## Important APIs and Data Structures

- `BlockGenerator` holds the `PollyIRBuilder`, original and generated `LoopInfo`, `ScalarEvolution`, `DominatorTree`, scalar alloca maps, escape-user maps, global value map, `IslExprBuilder`, and starting block for SCEV expansion.
- `ValueMapT`, `LoopToScevMapT`, `AllocaMapTy`, and `EscapeUsersAllocaMapTy` are central maps for old-to-new value remapping, loop induction replacement, scalar demotion, and outside-use repair.
- `copyStmt()`, `copyBB()`, `copyInstruction()`, `generateArrayLoad()`, `generateArrayStore()`, `generateScalarLoads()`, and `generateScalarStores()` are the primary block-statement codegen operations.
- `getNewValue()` classifies scalar uses through `VirtualUse` and resolves them from local maps, global maps, constants, synthesized SCEVs, hoisted loads, or intra/inter-statement scalar values.
- `RegionGenerator` extends the block generator with maps from original blocks to copied start/end blocks, per-block value maps, incomplete PHI tracking, and region-specific scalar exit handling.

Command-line switches in this file control alignment assumptions and debug tracing: `enable-polly-aligned`, `polly-codegen-add-debug-printing`, `polly-codegen-trace-stmts`, and `polly-codegen-trace-scalars`.

## Control Flow

For block statements, `BlockGenerator::copyStmt()` creates a local `BBMap`, splits the current insertion block, emits scalar reloads, optionally emits statement trace printing, copies relevant instructions, emits scalar stores, and removes dead copied instructions.

`copyInstruction()` skips terminators and synthesizable instructions, handles loads and stores through modeled memory accesses, delegates PHIs, skips ignored intrinsics, and otherwise clones scalar instructions via `copyInstScalar()`.

Array memory operations flow through `generateLocationAccessed()`: if ISL generated a replacement access expression, `IslExprBuilder` converts it into an address; otherwise the original pointer is remapped. Stores and scalar writes can be wrapped in `generateConditionalExecution()` when the access relation is only defined on a subdomain.

Scalar values are demoted through allocas. `createScalarInitialization()` stores incoming scalar values before the generated region. `generateScalarLoads()` reloads scalar reads at statement entry. `generateScalarStores()` writes statement outputs. `createScalarFinalization()` and `createExitPHINodeMerges()` merge optimized-path scalar results with fallback-path values after the SCoP.

For region statements, `RegionGenerator::copyStmt()` creates a dedicated region entry, breadth-first copies all blocks, repairs dominance, copies terminators after blocks exist, creates subregion loop counting PHIs for SCEV replacement, creates a dedicated exit copy, and stores values visible to other statements. PHIs are handled incrementally through `addOperandToPHI()` and `IncompletePHINodeMap`.

## Dependencies

This file depends on `IslExprBuilder` to lower ISL AST access expressions, `RuntimeDebugBuilder` for optional printf-style tracing, `VirtualInstruction` for scalar use classification, and `ScopInfo` for statement/access metadata.

LLVM dependencies include `DomTreeUpdater`, `LoopInfo`, `RegionInfo`, `ScalarEvolution`, `BasicBlockUtils`, `Local`, `SplitBlock`, `SplitBlockAndInsertIfThen`, instruction cloning APIs, dominance updates, and dead-instruction utilities.

ISL dependency is primarily through `isl_id_to_ast_expr` and statement/access domains.

## Integration Points

`IslNodeBuilder` calls these generators while walking the ISL AST. `CodeGeneration.cpp` sets up the builder, runtime conditional path, and finalization around this lower-level statement copying.

`ScopInfo` provides `ScopStmt`, `MemoryAccess`, and `ScopArrayInfo` objects. Correct scalar and array classifications from `ScopInfo.cpp` are required for the reload/store and alloca paths.

The generated IR is annotated by `PollyIRBuilder`/`ScopAnnotator`, and dominance/loop info updates here must remain valid for later LLVM cleanup passes and verification.

OpenMP or parallel subfunction generation can switch the generated function context using `switchGeneratedFunc()`, making `GlobalMap` redirection for scalar allocas important.

## Risks

Value remapping is the highest-risk area. `getNewValue()` must choose correctly among constants, synthesized SCEVs, hoisted values, global remaps, and local copied values. A wrong choice can create dominance violations or stale values.

Region copying is fragile because the original non-affine control flow is recreated in pieces. PHIs, terminators, loop membership, dominance, and subregion exits all need synchronized updates.

Scalar demotion relies on alloca initialization and finalization. Missing an outside user, exit PHI, or partial-domain condition can produce incorrect scalar values on the optimized path or fallback path.

Conditional execution for partial writes changes control flow while code is being generated. The region generator explicitly precomputes exit scalars before inserting these blocks; changes to that ordering can break PHIs.

Debug tracing code generates extra runtime calls and value materialization. It is useful for diagnostics but can expose latent remapping issues and should not be assumed free of side effects on code shape.

## Test and Build Signals

This file is compiled into the `Polly` target by `polly/lib/CMakeLists.txt`.

Relevant test signals include Polly ISL codegen tests for scalar reloads/stores, PHI handling, non-affine regions, OpenMP subfunctions, invariant loads, runtime debug output, partial writes, and generated IR verification.

Common failure signatures include LLVM verifier dominance errors, missing PHI incoming values, invalid loop info/dominator tree updates, wrong scalar final values, and changed `FileCheck` output for generated `polly.stmt.*` blocks or scalar allocas.
