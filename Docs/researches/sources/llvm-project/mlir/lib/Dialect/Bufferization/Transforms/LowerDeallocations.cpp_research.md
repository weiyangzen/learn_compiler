# Research: sources/llvm-project/mlir/lib/Dialect/Bufferization/Transforms/LowerDeallocations.cpp

## Purpose
This pass lowers `bufferization.dealloc` to MemRef/SCF/Arith/Func operations. It converts high-level ownership-aware deallocation with retain lists into concrete conditional `memref.dealloc` operations and, for general cases, uses a generated helper function to compute alias/ownership decisions.

## Important APIs/data structures
The main conversion pattern is `DeallocOpConversion : OpConversionPattern<bufferization::DeallocOp>`. It implements three lowering paths: `rewriteOneMemrefNoRetainCase`, `rewriteOneMemrefMultipleRetainCase`, and `rewriteGeneralCase`. Public APIs are `buildDeallocationLibraryFunction` and `populateBufferizationDeallocLoweringPattern`. The pass wrapper is `LowerDeallocationsPass`, using `DeallocHelperMap`.

## Control Flow
The pass validates that the root is a module or function-like op. For module roots, it scans for dealloc ops with more than one memref and inserts one private helper per symbol table. The dialect conversion marks `bufferization.dealloc` illegal and lowers it.

Simple one-memref/no-retain cases become `scf.if cond { memref.dealloc }`. One-memref/multiple-retain cases compare base pointers against retained memrefs, deallocate only if no retained alias exists, and return ownership booleans for retained values. General cases allocate temporary memrefs of base pointers and booleans, call `dealloc_helper`, conditionally deallocate each input, load retained ownership results, free temporary storage, and replace the original op.

## Dependencies
The pass depends on Arith, Bufferization, Func, MemRef, SCF, builtin memref types, and MLIR dialect conversion.

## Integration Points
It is the bridge from ownership-based buffer deallocation to lower-level dialects. It typically follows `OwnershipBasedBufferDeallocation`, which introduces `bufferization.dealloc`.

## Risks
Generic lowering cannot auto-create the helper when running directly on a function root, so multi-memref deallocs can fail outside module context. Runtime alias checks use aligned base-pointer indices, which model whole-buffer aliasing rather than subview precision. The helper insertion depends on symbol table scope.

## Test/build signals
Tests should cover empty deallocs, simple deallocs, retain aliasing, multiple memrefs, nested symbol tables, function-root failure paths, temporary memref cleanup, and dialect-conversion legality.
