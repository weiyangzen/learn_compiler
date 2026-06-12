# Research: sources/llvm-project/mlir/include/mlir/IR/BuiltinTypeInterfaces.h

## Purpose
`BuiltinTypeInterfaces.h` provides the C++ declarations and generated includes for builtin type interfaces. It supplies hand-written helper declarations used by generated dense element and floating-point type interface implementations.

## Important APIs/Data Structures
The `mlir::detail` namespace declares helpers for float dense-element support: `getFloatTypeDenseElementBitSize`, `convertFloatTypeToAttribute`, and `convertFloatTypeFromAttribute`. It also declares byte-level bit utilities `readBits` and `writeBits`, which read or write `APInt` values from byte-aligned raw data while handling endianness.

The file includes generated `BuiltinTypeInterfaces.h.inc` and `OpAsmTypeInterface.h.inc`, which provide interfaces defined in `BuiltinTypeInterfaces.td`, including vector element, dense element, float type, memref element, pointer-like, and shaped type interfaces.

## Control Flow
Concrete builtin and dialect types implement generated interface methods. Float type implementations can delegate dense-element conversion and storage-size logic to the helpers declared here. Dense storage readers use `readBits` to materialize integer bit patterns from raw bytes, and writers use `writeBits` to serialize them back.

## Dependencies
The header includes `mlir/IR/OpAsmSupport.h` and `mlir/IR/Types.h`, forward-declares LLVM floating semantics, and depends on generated interface includes. Its helper declarations require `Attribute`, `LogicalResult`, `Type`, `APInt`, and `SmallVectorImpl<char>`.

## Integration Points
`BuiltinTypes.h` includes this file to expose type interfaces on builtin types. `BuiltinAttributes.h` and dense element attribute code rely on `DenseElementTypeInterface` contracts emitted from the generated include. Parser/printer code uses `OpAsmTypeInterface` integration.

## Risks
Dense element conversion helpers are central to raw attribute serialization; endian or bit-width bugs affect dense constants and bytecode. The header is mostly declarations, so mismatches with out-of-line implementations or generated interface signatures can surface as link or compile failures. Adding methods in the TableGen file requires regenerated includes and concrete implementations.

## Test/Build Signals
Build signals include successful generation and inclusion of type interface `.inc` files plus linkage of helper implementations. Tests should cover dense element conversion for builtin floats, custom dense element types, endian-sensitive read/write bit behavior, op assembly type interface integration, and compile-time conformance of all builtin type interface implementers.
