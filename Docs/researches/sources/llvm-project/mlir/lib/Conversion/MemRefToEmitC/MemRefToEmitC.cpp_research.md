# Research: sources/llvm-project/mlir/lib/Conversion/MemRefToEmitC/MemRefToEmitC.cpp

## Purpose
This file implements MemRef-to-EmitC type conversion and rewrite patterns. It maps statically shaped identity-layout memrefs to `emitc.array` values and lowers allocation, copy, global, get-global, load, and store operations.

## Important APIs/data structures
`isMemRefTypeLegalForEmitC` defines the supported memref subset: static shape, identity layout, nonzero rank, and no zero dimensions. `MemRefToEmitCDialectInterface` registers conversion patterns with the generic ConvertToEmitC interface. Patterns include `ConvertAlloca`, `ConvertAlloc`, `ConvertCopy`, `ConvertGlobal`, `ConvertGetGlobal`, `ConvertLoad`, and `ConvertStore`. Helpers compute total byte size, derive pointers from arrays, strip pointer unrealized casts, and compute row-major linear indices.

## Control flow
Type conversion maps legal ranked memrefs to `emitc::ArrayType` of converted element type and uses unrealized casts as materializations. Stack `memref.alloca` becomes an `emitc.variable`. Heap `memref.alloc` computes `sizeof(element) * element_count`, calls `malloc` or aligned allocation, and casts to an element pointer. `memref.copy` emits `memcpy` over the full static byte size. Globals become `emitc.global`, including scalar special handling for rank-zero globals. Loads and stores either subscript EmitC arrays directly or linearize indices for pointer-backed memrefs.

## Dependencies
The file depends on ConvertToEmitC interfaces, EmitC dialect ops/types, MemRef dialect ops, builders, builtin types, diagnostics, pattern matching, type ranges, values, dialect conversion, STLExtras, and numeric utilities.

## Integration points
`registerConvertMemRefToEmitCInterface` lets the MemRef dialect contribute to broader EmitC conversion pipelines. `populateMemRefToEmitCTypeConversion` and `populateMemRefToEmitCConversionPatterns` are public composition APIs used by the pass file. The emitted calls rely on function-name constants from the conversion header for allocation and copy routines.

## Risks
Dynamic shapes, non-identity layouts, rank-zero non-global memrefs, zero-sized dimensions, and aligned stack allocations are rejected. Heap allocation only handles static legal memrefs and leaves lifetime/deallocation concerns outside this file. Linearization assumes row-major identity layout. Pointer handling depends on unrealized casts to bridge array and pointer representations, so cleanup or materialization ordering matters.

## Test/build signals
Tests should cover legal and illegal type conversion, alloca alignment rejection, malloc vs aligned allocation, memcpy byte-size computation, scalar and ranked globals, array-backed load/store, pointer-backed load/store linearization, and ConvertToEmitC interface registration. Build success requires EmitC and MemRef dialect symbols.
