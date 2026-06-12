# Research: sources/llvm-project/mlir/test/lib/Dialect/Test/TestTypes.h

## Purpose
This header declares Test dialect type support structures, parser specializations, recursive type storage, and includes generated type/interface declarations.

## Important APIs/Data Structures
Important structures are `FieldInfo`, `CustomParam`, `FieldParser<CustomParam>`, `FieldParser<std::optional<int>>`, `TestRecursiveTypeStorage`, and `TestRecursiveType`. It includes generated `TestTypeInterfaces.h.inc` and `TestTypeDefs.h.inc`.

## Control Flow
Most logic is inline support code: custom parameter allocation, equality/hash support, optional/custom parameter parsing, and mutable recursive type body mutation. Generated declarations supply the public type classes consumed elsewhere.

## Dependencies
It depends on `TestTraits.h`, bufferization type interfaces, builtin type interfaces, dialect implementation support, operation/type headers, and data layout interfaces.

## Integration Points
`TestTypes.cpp` implements generated custom methods and dialect registration. TableGen type definitions refer to `FieldInfo`, `CustomParam`, and `TestRecursiveTypeStorage`.

## Risks
Storage allocation and hashing must stay consistent with generated storage keys. `TestRecursiveType` is mutable; changing body mutation semantics can break recursive conversion and cyclic assembly tests.

## Test and Build Signals
Compilation of generated Test type classes is the main signal. Lit tests indirectly validate parser specializations through custom parameter assembly and recursive type round-trips.
