# Research: sources/llvm-project/mlir/lib/Dialect/OpenACC/Transforms/ACCBindRoutine.cpp

## Purpose

`ACCBindRoutine.cpp` implements the `acc-bind-routine` transform. The pass rewrites calls inside OpenACC offload regions when the called function is an OpenACC routine with a `bind(name)` clause. Instead of calling the original routine symbol, the call is retargeted to the bound device symbol selected for the configured device type or, if no device-specific binding exists, the default binding.

This pass is narrowly focused on call symbol rewriting. It does not clone routines, validate the bound target's signature, or lower routine bodies.

## Important APIs/data structures

The pass class is `ACCBindRoutine`, derived from the generated `acc::impl::ACCBindRoutineBase<ACCBindRoutine>`. Its option surface comes from the generated pass base, notably `deviceType`.

`getFirstAccRoutineOp(FunctionOpInterface funcOp, const SymbolTable &symTab)` resolves the `acc.routine` operation associated with a callee. For specialized routines it reads `SpecializedRoutineAttr`; otherwise it reads `RoutineInfoAttr` and uses the first routine symbol reference.

`isACCRoutineBindDefaultOrDeviceType(RoutineOp op, DeviceType deviceType)` checks whether the routine has either symbol or string bind metadata and whether a default or device-specific bind value exists.

The pass uses `OffloadRegionOpInterface` to find offload regions, `CallOpInterface` to inspect and rewrite call targets, `SymbolTable` to resolve functions and routines, `RoutineInfoAttr` and `SpecializedRoutineAttr` to identify OpenACC routines, and `OpenACCSupport` to emit an NYI diagnostic for unsupported multiple-routine metadata.

## Control Flow

`runOnOperation()` runs on a `func.func`. It first finds the parent `ModuleOp`; without a module it returns because symbol lookup would be incomplete. It then builds a module `SymbolTable` and obtains `OpenACCSupport` either from a cached parent analysis or local analysis.

The pass walks operations inside the current function and filters to operations implementing `acc::OffloadRegionOpInterface`. For each offload region, it walks the offload region body and visits every `CallOpInterface`.

Each call is ignored unless it has a callable symbol reference. The callee symbol's leaf reference is resolved to a `FunctionOpInterface` in the module symbol table. Non-functions, unresolved functions, and functions that are neither regular OpenACC routines nor specialized OpenACC routines are ignored.

For regular routine metadata, the pass rejects callees associated with more than one `acc.routine`; it emits an NYI diagnostic and marks the pass as failed. Otherwise, it resolves the routine op, checks for an applicable bind value, chooses a device-specific bind if present or a default bind as fallback, converts string binds to `FlatSymbolRefAttr`, and calls `setCalleeFromCallable` on the call op.

After the walk, any NYI failure triggers `signalPassFailure()`.

## Dependencies

The file depends on generated OpenACC pass definitions from `Passes.h.inc`, OpenACC dialect declarations, OpenACC support analysis, function dialect ops, MLIR symbol tables, and MLIR call interfaces.

It assumes call operations implement `CallOpInterface::getCallableForCallee()` and `setCalleeFromCallable()` correctly. It also assumes routine metadata has already been attached to functions and that referenced `acc.routine` symbols are present in the parent module.

## Integration Points

This pass sits between frontend/dialect routine annotation and later device-code lowering. Frontend lowering or earlier routine passes create `acc.routine` operations and routine info attributes; this pass makes offload-region calls target the bound implementation that later codegen should lower or link.

The pass is generic over offload-region producers. It can process OpenACC codegen regions and any other operation that implements `OffloadRegionOpInterface`, including externally attached models such as `gpu.launch` when the OpenACC dialect is loaded.

It integrates with specialization flows through `isSpecializedAccRoutine` and `SpecializedRoutineAttr`, allowing calls to specialized routine functions to be rebound through their originating routine metadata.

## Risks

The pass resolves callees by leaf symbol reference in the module symbol table. Nested symbol references, overloaded symbol tables, or calls whose target is not a simple function-like module symbol may be ignored or rewritten imprecisely.

Multiple `acc.routine` entries on one function are currently unsupported and cause pass failure. Code that expects device-type-specific selection across multiple routine declarations must be handled before this pass or extended here.

String bind names are converted directly to flat symbol references without checking that the target symbol exists or that its function type matches the original call. Later symbol resolution or conversion stages must catch missing or incompatible targets.

Device-type fallback is simple: prefer the configured device type, then default. If both symbol and string bind arrays contain entries for overlapping device types, the `RoutineOp::getBindNameValue` ordering determines the result.

## Test/build signals

Tests should cover calls inside offload regions to regular routines with default `bind`, routines with device-type-specific `bind`, specialized routines, routines without bind metadata, non-routine callees, unresolved callees, and calls outside offload regions. FileCheck should verify only in-region call callee symbols are rewritten.

Negative tests should cover a callee with multiple `acc.routine` metadata entries and check for the NYI diagnostic and pass failure. Additional useful signals include string bind conversion to flat symbol refs and symbol bind preservation as `SymbolRefAttr`.

Build failures are likely if routine metadata accessors, `OffloadRegionOpInterface`, `CallOpInterface`, or generated pass option names change.
