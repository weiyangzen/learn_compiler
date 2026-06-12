# Research: sources/llvm-project/mlir/lib/Dialect/OpenMP/IR/OpenMPDialect.cpp

## Purpose

This file is the main C++ implementation companion for the MLIR OpenMP dialect. It registers generated OpenMP operations, attributes, types, and promised interfaces, then supplies the handwritten builders, parsers, printers, verifiers, region verifiers, symbol-use checks, and helper routines that cannot be expressed directly in TableGen. It covers clause syntax, region argument syntax, target/offload semantics, loop wrapper structure, canonical loop transformation metadata, reduction/private clause regions, atomic restrictions, cancellation nesting, iterator validation, and shared-memory allocation verification.

## Important APIs and data structures

- `OpenMPDialect::initialize()` registers generated ops/attrs/types, promises the LLVM conversion interface, attaches pointer-like external models for `MemRefType` and `LLVM::LLVMPointerType`, and attaches default offload/declare-target interfaces to `ModuleOp`, LLVM globals/functions, and `func::FuncOp`.
- Small helper constructors `makeArrayAttr`, `makeDenseBoolArrayAttr`, and `makeDenseI64ArrayAttr` normalize empty clause vectors to absent attributes.
- Custom parser/printer helpers implement OpenMP assembly fragments: allocate/allocator, linear, aligned, schedule, order, grainsize, num_tasks, heap allocation, dyn_groupprivate, reductions, copyprivate, depend, map clauses, capture kinds, member indices, uniform, affinity, and iterator headers.
- Region-argument support is centralized through `MapParseArgs`, `PrivateParseArgs`, `ReductionParseArgs`, `AllRegionParseArgs` and matching print structs. These drive custom region syntaxes for `omp.target`, private/reduction/task-reduction regions, and use-device clauses.
- Common verifiers include `verifyReductionVarList`, `verifyPrivateVarList`, `verifyDependVarList`, `verifyMapClause`, `verifyAlignedClause`, `verifyLinearModifiers`, `verifySynchronizationHint`, and `verifyDynGroupprivateClause`.
- Target execution analysis is exposed via `TargetOp::getInnermostCapturedOmpOp()` and `TargetOp::getKernelExecFlags()`, returning `TargetExecMode` such as generic, SPMD, or no-loop.
- Canonical loop infrastructure includes `CanonicalLoopInfoType`, `NewCliOp`, `CanonicalLoopOp`, `decodeCli`, `TileOp`, `FuseOp`, and `UnrollHeuristicOp`.

## Control flow

Initialization happens first through generated include fragments and interface attachment. Parsing flows from TableGen custom directives into static parser helpers that populate operand/type vectors and attributes, often followed by region parsing with constructed entry block arguments. Printing mirrors those helpers by extracting block-argument groups through `BlockArgOpenMPOpInterface`.

Verification is distributed per operation. Target data operations first validate depend clauses, map entry definitions, and map-type legality. Structured constructs validate region nesting and composite wrapper invariants. Loop constructs verify wrapper shape and `omp.loop_nest` bound/IV consistency. Reduction and private declarative ops verify region argument counts, yielded values, and type compatibility. Atomic ops run common checks plus memory-order and hint restrictions. Cancellation ops walk to the nearest OpenMP structural parent to enforce legal enclosing constructs.

Canonical loop transformation verification decodes CLI values, ensures at most one generator and consumer, checks tiling/fusion arity, and for canonical-loop tiling validates nested, perfect, rectangular loop structure.

## Dependencies

The file depends on MLIR IR/parser/printer infrastructure, symbol tables, side-effect and fold interfaces, function interfaces, LLVM dialect types and operations, OpenMP generated `.inc` files, OpenMP clause operand definitions, and LLVM ADT utilities such as `TypeSwitch`, `SmallVector`, `DenseSet`, and traversal helpers. It also relies on generated operation/type/attribute declarations from OpenMP TableGen files.

## Integration points

- TableGen-generated ops call these custom parse/print/verify/build methods through declarations in the generated OpenMP op classes.
- Conversion and lowering depend on attached dialect interfaces and on verifier-enforced invariants for map entries, target execution modes, private regions, reductions, and canonical loop metadata.
- OpenMP transform passes consume APIs defined here, including `TargetOp` private/map accessors, `PrivateClauseOp` regions, `OffloadModuleInterface`, `DeclareTargetInterface`, `AllocSharedMemOp`, and canonical loop transformation operations.
- Textual MLIR round-tripping depends heavily on the custom clause parsers/printers and region argument printers staying symmetric.

## Risks

- This file is broad and high blast-radius: small grammar or verifier changes can affect many OpenMP assembly forms and downstream tests.
- Several parsers accept keywords by accumulating flags; unknown map/capture keywords are not always rejected locally, so generated constraints or later verifiers must cover malformed cases.
- Region-argument clause parsing and printing assumes aligned operand/type/symbol/byref/map-index counts. Any new clause variant must update both parse and print sides.
- Target execution-mode detection is pattern-sensitive and may silently fall back to generic mode when nesting or composite markers diverge from expected structures.
- Private/reduction verification depends on nearby symbol lookup and exact type matching; dialects that introduce wrapper or pointer-like types need compatible interfaces.
- Canonical loop transformation verification is intentionally incomplete for non-`omp.canonical_loop` applyees.

## Test/build signals

Build coverage comes through the OpenMP dialect library and generated OpenMP op/attr/type includes. Useful test signals include MLIR parser/printer round-trip tests for OpenMP clauses, verifier-negative tests for malformed maps/private/reductions/atomics/cancellation, target execution-mode tests, and canonical loop transformation tests for CLI generator/consumer errors, tiling arity, perfect nesting, and rectangularity.
