# Research: sources/llvm-project/mlir/include/mlir/Interfaces/DataLayoutInterfaces.h

## Purpose
Declares MLIR's data layout query interface layer, including support for data layout specs, type/dialect layout hooks, target system/device specs, and the cached `DataLayout` query object.

## Important APIs and Data Structures
Aliases include `DataLayoutEntryKey`, `DataLayoutEntryList`, target device spec refs, and identified entry maps. `detail` declares default handlers for type size, bit size, ABI/preferred alignment, index bitwidth, endianness, memory spaces, mangling mode, stack alignment, function pointer alignment, legal int widths, device properties, entry filtering, spec verification, and scalable-size division. `DataLayout` exposes cached query methods for type size/alignment/index width and target layout properties.

## Control Flow
Generated interfaces are included first, then `DataLayout` combines layout specs from an operation/module scope and ancestors. Query methods check cache validity, look up cached answers, and otherwise dispatch through default handlers and interface implementations. Spec verifiers dispatch to entry, type, and dialect verifiers.

## Dependencies
Includes attributes, dialect interfaces, op definition, LLVM `DenseMap`, `MapVector`, and `TypeSize`; includes generated data layout attr/dialect/op/type interface headers.

## Integration Points
Used by lowering, conversion, target-specific analyses, and dialects that define pointer-like types or target data layout entries. `DataLayout::closest` connects arbitrary operations to the nearest layout scope.

## Risks
`DataLayout` caches become stale when enclosing specs mutate; callers must rebuild. Debug-only validity checks may catch stale use only with ABI-breaking checks. Default handlers must align with builtin type semantics and dialect overrides.

## Test and Build Signals
Tests should cover builtin and dialect type layout queries, nested spec compatibility, target device properties, cache invalidation expectations, generated interface build targets, and scalable `TypeSize` arithmetic.
