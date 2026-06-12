# Research: sources/llvm-project/mlir/lib/Dialect/OpenACC/IR/OpenACC.cpp

## Purpose

`OpenACC.cpp` is the main handwritten implementation for the MLIR OpenACC dialect operations, attributes, type interfaces, parsers, printers, verifiers, canonicalization hooks, memory-effect models, and utility accessors. It complements the generated TableGen operation classes by supplying semantic checks and helper behavior for data clauses, compute constructs, loops, routine metadata, runtime control operations, atomics, declare operations, and recipe operations.

The file also attaches OpenACC interfaces to non-OpenACC types and operations. This lets `memref`, `llvm.ptr`, `memref.global`, `memref.get_global`, and `gpu.launch` participate in OpenACC pointer-like, global-variable, address-of-global, and offload-region flows without making those dialects depend on OpenACC.

## Important APIs/data structures

Important type and operation interface models include `MemRefPointerLikeModel`, `LLVMPointerPointerLikeModel`, `MemrefAddressOfGlobalModel`, `MemrefGlobalVariableModel`, and `GPULaunchOffloadRegionModel`. The memref model classifies scalar versus array variables, generates stack or heap allocations, emits deallocations when needed, copies compatible memrefs, loads and stores rank-zero memrefs, and casts across memref forms or delegates to other pointer-like implementations. The LLVM pointer model emits LLVM loads, stores, address-space casts, pointer/integer casts, and a fallback unrealized conversion cast.

`OpenACCDialect::initialize()` registers generated ops, attributes, and types, then attaches those interface models. Region-branch behavior is implemented for `acc.parallel`, `acc.kernels`, `acc.serial`, `acc.data`, `acc.host_data`, and `acc.loop`; `acc.terminator` implements a terminator successor-operand interface with no forwarded operands.

The file defines many reusable helpers for device-type segmented operands: `addDeviceTypeAffectedOperandHelper`, `hasDeviceType`, `findSegment`, `getValuesFromSegments`, `getWaitDevnumValue`, `getWaitValuesWithoutDevnum`, and verifiers for operand count and segment consistency. Parser/printer helpers cover var/accVar operands, inferred `varType`, recipe symbols, `num_gangs`, wait clauses, device-type operands, keyword-only clauses, combined-loop attributes, loop control, gang clauses, routine gang/bind clauses, and device-type arrays.

Core verifier/helper families include data entry and exit verifiers such as `checkVarAndVarType`, `checkVarAndAccVar`, `checkNoModifier`, `checkValidModifier`, and `checkRecipe`; recipe region builders for `PrivateRecipeOp` and `FirstprivateRecipeOp`; compute/data op verifiers for `ParallelOp`, `SerialOp`, `KernelsOp`, `DataOp`, `HostDataOp`, `EnterDataOp`, `ExitDataOp`, `UpdateOp`, and `WaitOp`; and loop/routine verifiers for parallelism attribute consistency.

At the bottom, dialect utility functions expose common data-clause properties through `TypeSwitch`: `getVarPtr`, `getVar`, `getVarType`, `getAccPtr`, `getAccVar`, `getVarPtrPtr`, `getBounds`, `getAsyncOperands`, `getAsyncOperandsDeviceType`, `getAsyncOnly`, `getVarName`, `getDataClause`, `getImplicitFlag`, and `getDataOperands`.

## Control Flow

Initialization starts by registering generated dialect entities and attaching external models. Once loaded, operation-specific control flow is split across verifiers, builders, add-clause helpers, parsers/printers, memory-effect callbacks, and canonicalization patterns.

Data clause operations verify that their `DataClause` value matches the operation intent, that `var` is pointer-like or mappable, that pointer-like `varType` captures the pointee rather than the pointer itself, and that modifiers are limited to forms allowed by each clause. Entry operations such as private, firstprivate, reduction, copyin, create, present, and deviceptr also require matching recipes or matching input/output types where appropriate. Exit/update operations verify their original clause compatibility and modifier restrictions.

Recipe creation flows through `createInitRegion`, `createCopyRegion`, and `createDestroyRegion`. For `MappableType`, these call the mappable type's private-init, copy, and destroy hooks and preserve `VariableInfoAttr`; for `PointerLikeType`, they use allocation, copy, and free hooks. `PrivateRecipeOp::createAndPopulate` emits init and optional destroy regions, while `FirstprivateRecipeOp::createAndPopulate` also emits a copy region. Verification ensures recipe regions have expected arguments and yield behavior.

Compute and data constructs use segmented operand bookkeeping. `ParallelOp`, `SerialOp`, and `KernelsOp` compute their data operand offsets from optional operands, expose getters for async, wait, gang, worker, and vector clauses by device type, and provide add-clause helpers that update both operand ranges and companion device-type/segment attributes. Canonicalizers remove operations with constant-false `ifCond` or erase true conditions, with region-bearing ops inlining their regions when the condition is false.

`LoopOp::verify()` checks loop-control operand sizes, collapse metadata, duplicate device types, gang/worker/vector/tile segment metadata, mutual exclusion of `auto`, `independent`, and `seq`, the required default parallelism mode, incompatibility between `seq` and gang/worker/vector, private/reduction operands, combined construct values, and region shape. Container-like loops must contain enough nested loop-like operations for collapse and must not contain sibling loops in the collapsed nest.

Routine handling verifies mutually exclusive or uniquely specified parallelism levels per device type, parses `bind` as either symbol or string values, provides getters for device-type-specific bind and gang values, and add helpers for seq/vector/worker/gang/bind metadata. Runtime ops such as `init`, `shutdown`, `set`, `update`, and `wait` enforce nesting and operand consistency rules.

## Dependencies

This file depends on generated OpenACC dialect includes for op, enum, attribute, type, and interface declarations. It uses MLIR core IR APIs for builders, attributes, regions, symbol tables, parsing/printing, region branch interfaces, memory effects, operation interfaces, and dialect conversion support.

Dialect dependencies include `arith` for constants and casts, `memref` for allocation/copy/load/store/cast/global operations, `gpu` for address spaces and launch-body interface attachment, and `LLVM` for opaque pointer load/store/cast behavior. It also depends on OpenACCMP common interfaces and LLVM utilities such as `SmallSet`, `TypeSwitch`, and `LogicalResult`.

The handwritten implementation assumes TableGen operand segment names, generated accessors, generated traits, and generated operation categories such as `ACC_DATA_ENTRY_OPS`, `ACC_DATA_EXIT_OPS`, `ACC_COMPUTE_AND_DATA_CONSTRUCT_OPS`, and `ACC_COMPUTE_CONSTRUCT_AND_LOOP_OPS` remain aligned with this file.

## Integration Points

The dialect implementation is the verifier and API layer used by Flang lowering, OpenACC transformation passes, conversion passes, and downstream GPU/LLVM lowering. Frontend lowering relies on add-clause helpers to assemble valid segmented operands and on recipe creation helpers for private and firstprivate lowering.

Transform passes depend on query methods such as `hasAsyncOnly`, `getWaitValues`, `getNumGangsValues`, `getNumWorkersValue`, `getVectorLengthValue`, `LoopOp::getDefaultOrDeviceTypeParallelism`, routine bind getters, and data-clause utility functions. The compute-lowering and bind-routine passes in this group are direct consumers of these APIs.

Memory-effect modeling integrates OpenACC ops with MLIR side-effect analysis. Data entry/exit effects read and write runtime counters, current device state, host variables, and accelerator variables; recipe and reduction ops expose enough effects for canonicalization and scheduling to avoid treating them as pure.

External model attachment is also an integration point. Memrefs and LLVM pointers become OpenACC pointer-like values, memref globals become OpenACC global variables, and `gpu.launch` can be viewed through `OffloadRegionOpInterface`, enabling generic OpenACC analyses to inspect GPU launch bodies.

## Risks

The main risk is operand-segment drift. Many operations encode per-device-type clauses with parallel operand, segment, boolean, and attribute arrays. A mismatch between generated TableGen definitions and these helpers can create invalid IR, incorrect parsing/printing, or getters that return the wrong segment.

Pointer-like behavior is intentionally broad but uneven. Static memrefs use `memref.alloca`, dynamic ranked memrefs use `memref.alloc` only when the original variable is available, unranked memrefs are not allocated, memref copies require identical element type and shape, and scalar loads/stores only handle rank-zero memrefs. LLVM pointer casts fall back to unrealized conversion casts, so later conversion passes must resolve them.

Recipe generation depends on `MappableType` and `PointerLikeType` implementations producing compatible allocations, copies, destroys, yields, and metadata. Missing or partial external models can cause recipe creation to fail silently by returning `std::nullopt`, or can create recipes that verify locally but do not lower correctly later.

Loop verification is strict and structurally sensitive. Container-like and unstructured loop forms can fail if nested loop-like operations are not arranged exactly as expected, and duplicate or missing default parallelism metadata invalidates otherwise plausible loop IR.

Routine and device-type handling risks include ambiguous duplicate device types, fallback from device-specific bind names to default bind names, and assumptions that `RoutineInfoAttr` references resolve to actual `acc.routine` operations. The bind-routine transform depends on these invariants.

## Test/build signals

Compile-time signals include failures when generated OpenACC op accessors, operand segment names, enum names, or interface declarations change. Runtime verifier signals include invalid data clause values, missing recipes, mismatched var/accVar types, inconsistent segment counts, duplicate device types, invalid loop region shapes, invalid routine parallelism metadata, and illegal wait/async combinations.

Useful `mlir-opt` and FileCheck coverage should exercise data entry/exit verification, private and firstprivate recipe generation for memref and mappable types, segmented device-type parsing/printing, wait clauses with and without devnum, constant-if canonicalization, loop parallelism combinations, container-like and unstructured loop verification, routine bind/gang/seq metadata, `update`/`wait` verification, and utility getters used by downstream passes.

Build or test failures in downstream OpenACC transforms often point back to this file when they involve clause getters, offload-region interfaces, memory effects, pointer-like allocation/copy/free behavior, or parser/printer round trips for OpenACC assembly.
