# Research: sources/llvm-project/mlir/lib/Dialect/LLVMIR/IR/LLVMTypes.cpp

## Purpose

This file implements the MLIR LLVM dialect type system. It defines parsing and printing helpers for generated TypeDefs, verification for LLVM arrays, functions, pointers, and structs, data-layout behavior for LLVM aggregate and pointer types, target extension type properties, LLVM-compatible type predicates, vector helpers, primitive size calculation, and dialect type registration.

It is the semantic counterpart to `LLVMTypeSyntax.cpp`: syntax is parsed and printed there, while this file decides which type combinations are valid, how large and aligned LLVM types are, and whether a type is compatible with LLVM dialect operations.

## Important APIs/data structures

- `parseFunctionTypes` and `printFunctionTypes` implement the custom function parameter list, including variadic `...`.
- `parseExtTypeParams` and `printExtTypeParams` implement target extension type parameters, with type parameters required before integer parameters.
- `LLVMArrayType::isValidElementType`, `get`, `getChecked`, and `verify` enforce legal array element types.
- `LLVMArrayType` data-layout methods compute size, bit size, ABI alignment, and preferred alignment from the element type.
- `LLVMFunctionType::isValidArgumentType`, `isValidResultType`, `get`, `getChecked`, `clone`, `getReturnTypes`, and `verify` enforce LLVM function type rules.
- `extractPointerSpecValue`, `getPointerDataLayoutEntry`, and `LLVMPointerType` data-layout methods implement pointer size, ABI alignment, preferred alignment, and index bitwidth.
- `LLVMPointerType::areCompatible` and `verifyEntries` validate data-layout evolution and pointer layout specs.
- `LLVMStructType` constructors and mutators handle identified, literal, opaque, newly named, packed, initialized, and body-bearing structs.
- `LLVMStructType` data-layout methods compute struct size, ABI alignment, preferred alignment, layout compatibility, and layout entry verification.
- `LLVMTargetExtType::hasProperty` and `supportsMemOps` model selected LLVM target extension type behavior for SPIR-V, AArch64 `svcount`, and AMDGPU named barrier types.
- Compatibility helpers include `isCompatibleOuterType`, `isCompatibleType`, `isLoadableType`, `isCompatibleFloatingPointType`, `isCompatibleVectorType`, `getVectorNumElements`, `isScalableVectorType`, `getVectorType`, and `getPrimitiveTypeSizeInBits`.
- `LLVMDialect::registerTypes`, `parseType`, and `printType` connect these definitions to the dialect.

## Control Flow

Generated TypeDef code is included after local custom parser/printer helpers, so generated type classes can call `parseFunctionTypes`, `printFunctionTypes`, `parseExtTypeParams`, and `printExtTypeParams`.

Array construction validates that element types exclude void, label, metadata, function, and token types. Array size is computed as aligned element storage size times element count, and array alignment is inherited from the element type.

Function construction validates one LLVM result type and zero or more argument types. Arguments cannot be void, function types, or opaque structs. Results cannot be function, metadata, or label types. `clone` adapts FunctionTypeInterface-style empty result lists to an LLVM void result and rejects multiple results.

Pointer layout lookup scans data-layout entries for a pointer type in the same address space. Explicit entries store size, ABI alignment, preferred alignment, and optional index bitwidth as dense i64 values. If no explicit entry exists for address space zero, default 64-bit pointers with 8-byte alignment are used. Non-default address spaces fall back to the default pointer layout through the `DataLayout` query path.

Struct construction distinguishes identified, literal, and opaque storage. Identified structs can be created first and initialized later through `setBody`; literal structs carry their body directly. Struct size walks elements in order, aligns each element unless packed, adds element size, tracks maximum alignment, and pads the final struct size to the struct alignment for correct array layout. Struct data-layout entries can raise ABI or preferred alignment for empty literal structs, while packed structs have ABI alignment 1.

Target extension behavior is name-based. SPIR-V extension types are marked zero-initializable and global-capable and support memory operations. AArch64 `aarch64.svcount` supports memory operations. AMDGPU named barriers can be global.

Compatibility checking is recursive and cached in the loaded `LLVMDialect` when available. It accepts LLVM dialect primitive/container types, signless integers, one-dimensional vectors whose element type is compatible, target extension type parameters that are compatible, and pointer-like types with no element type, no metadata, and an LLVM address-space attribute. `isLoadableType` further excludes void, function, opaque struct, and target extension types that do not support memory operations.

## Dependencies

The file depends on `TypeDetail.h`, `LLVMAttrs.h`, `LLVMDialect.h`, `LLVMTypes.h`, MLIR builtin types, dialect implementation support, and type support. It includes generated files `LLVMTypeInterfaces.cpp.inc` and `LLVMTypes.cpp.inc`.

It relies on MLIR `DataLayout` and `DataLayoutEntryInterface` APIs for type size and alignment semantics, `DenseIntElementsAttr` for layout specs, `LLVMAddrSpaceAttrInterface` for compatible pointer-like memory spaces, and LLVM utilities such as `TypeSwitch`, `TypeSize`, `ElementCount`, and floating-point semantics.

## Integration Points

The type verifier methods are called by generated TypeDef constructors and checked builders. The data-layout interface methods are queried by MLIR's `DataLayout` infrastructure, by LLVM dialect operations, and by transformations such as the memory-slot logic in `LLVMMemorySlot.cpp`.

The dialect registration, parse, and print methods integrate these type definitions into `LLVMDialect`. Parsing and printing delegate to `LLVMTypeSyntax.cpp`, while generated TypeDef code uses the custom helper functions in this file for functions and target extension types.

Compatibility predicates are central integration points for operation verification and assembly printing. `isCompatibleType`, `isLoadableType`, vector helpers, and primitive size helpers determine which built-in MLIR types may participate in LLVM dialect operations.

## Risks

- Pointer data-layout specs mix bit-sized fields for size/index and byte-sized fields for alignment after conversion. Misinterpreting those units would affect all pointer size and alignment queries.
- Pointer layout compatibility checks must preserve ABI compatibility across layout changes. The code permits stricter-compatible old alignments but rejects changed sizes or incompatible new ABI alignments.
- Struct layout must match LLVM IR layout rules, including packed structs, per-element ABI alignment, and tail padding. Any drift affects GEP offset calculations and memory-slot destructuring.
- Identified structs are mutable until initialized. Reusing a name with a different body or treating uninitialized identified structs as loadable would break type invariants.
- Compatibility caching for recursive types must avoid both infinite recursion and permanently caching failed intermediate states.
- Target extension type behavior is name-based and intentionally partial. New LLVM target extension semantics require updates here or operations may reject valid memory/global uses.
- `parseExtTypeParams` forbids interleaving type and integer parameters. This matches the documented grammar here but is a compatibility risk if future target extension syntax changes.

## Test/build signals

Relevant tests include LLVM dialect type verifier tests for invalid array, function, and struct element types; function cloning behavior; data-layout tests for pointer specs, address spaces, index bitwidth fallback, struct alignment entries, packed struct layout, and layout compatibility; target extension type property tests; and compatibility predicate tests for signless integers, vectors, pointer-like types, opaque structs, and loadable target extension types.

Build signals include successful compilation of generated `LLVMTypes.cpp.inc` and `LLVMTypeInterfaces.cpp.inc` against the helper functions in this file, successful registration of all LLVM dialect types, and assembly parser/printer round trips through `LLVMDialect::parseType` and `LLVMDialect::printType`.
