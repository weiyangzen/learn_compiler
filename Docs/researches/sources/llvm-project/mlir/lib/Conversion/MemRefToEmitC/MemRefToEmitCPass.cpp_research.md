# Research: sources/llvm-project/mlir/lib/Conversion/MemRefToEmitC/MemRefToEmitCPass.cpp

## Purpose
This file implements the pass wrapper for MemRef-to-EmitC conversion and adds required standard include operations for emitted C/C++ library calls.

## Important APIs/data structures
`ConvertMemRefToEmitCPass` derives from the generated pass base and uses a local `TypeConverter`. `addStandardHeader` inserts `emitc::IncludeOp`. The pass configures `ConvertMemRefToEmitCOptions`, populates type conversion and rewrite patterns, and tracks existing standard headers with `llvm::SmallSet<StringRef, 4>`.

## Control flow
The pass first adds a fallback conversion for types supported by EmitC, then installs MemRef-to-EmitC type and op conversions. It marks the MemRef dialect illegal and EmitC dialect legal, applies partial conversion, and stops on failure. After conversion, it walks existing standard includes, then walks `emitc.call_opaque` operations and inserts `<stdlib.h>`/`<cstdlib>` for allocation calls or `<string.h>`/`<cstring>` for `memcpy`, depending on the `lowerToCpp` option.

## Dependencies
The file depends on MemRefToEmitC pass/pattern headers, EmitC and MemRef dialects, attributes, pass infrastructure, dialect conversion, `SmallSet`, `StringRef`, and generated conversion pass definitions.

## Integration points
The pass composes the lower-level pattern APIs from `MemRefToEmitC.cpp` into an executable conversion pass. Header insertion integrates converted IR with EmitC translation so emitted C/C++ has declarations for allocation and copy routines.

## Risks
Header insertion only scans `emitc.call_opaque` callees matching known allocation/copy names. If later patterns use additional C library functions, this pass must be extended. `StringRef` values stored in `SmallSet` refer to attributes owned by the module, which is stable during the pass but should not escape it. Includes are inserted after conversion, so failed conversion produces no header updates.

## Test/build signals
Tests should verify MemRef dialect illegality, fallback EmitC type conversion, C vs C++ header selection, duplicate include avoidance, and header insertion for malloc/aligned allocation/memcpy. Build success requires generated pass definitions and EmitC/MemRef dialect linkage.
