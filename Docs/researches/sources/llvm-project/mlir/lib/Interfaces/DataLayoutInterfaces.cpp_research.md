# Research: sources/llvm-project/mlir/lib/Interfaces/DataLayoutInterfaces.cpp

## Purpose
This file implements default MLIR data layout behavior, data layout lookup/caching, layout spec verification, target system spec verification, and generated data layout interfaces.

## Important APIs/data structures
Default APIs compute type size, bit size, ABI alignment, preferred alignment, index bitwidth, endianness, memory spaces, mangling mode, stack alignment, function pointer alignment, legal int widths, and device properties. `DataLayout` caches per-type and identifier queries. `DataLayoutSpecInterface::bucketEntriesByType`, `verifyDataLayoutSpec`, and `verifyTargetSystemSpec` validate entry groups.

## Control Flow
Defaults handle integer/float, complex, index, vector, and `DataLayoutTypeInterface` types, otherwise fatal-error. Layouts are collected from enclosing module/data-layout ops and combined from outermost to innermost. `DataLayout` query methods check validity, retrieve matching entries from the original spec, dispatch to scoped `DataLayoutOpInterface` overrides when present, and cache results.

## Dependencies
It depends on builtin dialect/ops/types, operation interfaces, LLVM `TypeSwitch`, math utilities, dense attributes, target system spec interfaces, and generated data layout `.cpp.inc` files.

## Integration Points
This is the central service for lowering and codegen-like transformations that need target-aware type size/alignment and memory-space information. Dialects integrate by implementing data layout type, dialect, spec, or op interfaces.

## Risks
Missing layout data for unsupported types is a fatal error, not a recoverable diagnostic. ABI-breaking checks assert if cached `DataLayout` objects outlive layout mutations. Integer and float entry formats are tightly validated and must use expected dense i64 or integer attributes.

## Test/build signals
Signals include data layout parser/verifier tests, target/device spec tests, size/alignment query tests, and build of `MLIRDataLayoutInterfaces`.
