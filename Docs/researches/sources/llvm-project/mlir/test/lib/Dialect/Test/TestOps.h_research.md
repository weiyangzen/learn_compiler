# Research: sources/llvm-project/mlir/test/lib/Dialect/Test/TestOps.h

## Purpose
This header exposes Test dialect operation classes and shared support structures. It supplies the C++ types and helper declarations needed by generated op declarations and handwritten op implementations.

## Important APIs/data structures
Handwritten support includes side-effect resource types (`TestResource`, non-addressable resources, and subresources), `PropertiesWithCustomPrint`, `test_properties::MyPropStruct`, `VersionedProperties`, and bytecode property read/write declarations. The generated `TestOps.h.inc` provides concrete operation class declarations.

The property structs define equality, hashing, dictionary conversion, custom parsing/printing, and bytecode hooks. Resource classes provide names, parent relationships, and addressability for side-effect interface tests.

## Control flow
There is no direct runtime control flow except inline equality/hash helpers. The header declares callbacks implemented in `TestDialect.cpp` and `TestOpDefs.cpp`; generated operation classes call those callbacks for properties, bytecode, folding, interfaces, and custom behavior.

## Dependencies
The header depends on Test attributes, interfaces, and types; MLIR bytecode; bufferization interfaces; DLTI; Func; LLVM/NVVM and Linalg dialect/interface headers; core IR; symbol tables; call/control-flow/derived-attribute/infer-type/infer-range/loop/memory-slot/side-effect/value-bounds/view-like interfaces; and LLVM containers.

## Integration points
`TestOps.h` is included by `TestDialect.cpp`, `TestDialectInterfaces.cpp`, `TestFromLLVMIRTranslation.cpp`, `TestOpDefs.cpp`, and `TestOps.cpp`. Generated op declarations are registered by the dialect and implemented by generated `.inc` files plus handwritten methods.

## Risks
The include list is broad because generated op declarations require many interface types. Pruning includes can break generated code. Property helper signatures must match TableGen property definitions. Resource hierarchy changes can affect memory-effect alias/disjointness tests. Bytecode hooks must stay synchronized with dialect versioning logic.

## Test/build signals
Build signals are generated op declarations compiling with all required interface types. Runtime signals include operation construction, side-effect resource queries, property parse/print/bytecode roundtrips, memory-slot interface behavior, bufferization, and operation interface dispatch.
