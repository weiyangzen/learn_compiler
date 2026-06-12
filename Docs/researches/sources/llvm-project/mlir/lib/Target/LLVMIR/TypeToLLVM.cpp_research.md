# Research: sources/llvm-project/mlir/lib/Target/LLVMIR/TypeToLLVM.cpp

## Purpose
This file translates MLIR LLVM dialect and compatible builtin types into LLVM IR types. It is used by LLVM IR export paths to materialize the exact `llvm::Type` objects needed by `llvm::Module` construction.

## Important APIs/data structures
- `LLVM::TypeToLLVMIRTranslator` is the public wrapper with `translateType(Type)` and `getPreferredAlignment(Type, const llvm::DataLayout &)`.
- `detail::TypeToLLVMIRTranslatorImpl` owns an `llvm::LLVMContext` reference and a `DenseMap<Type, llvm::Type *>` cache.
- Direct mappings cover LLVM void/token/label/metadata/x86 AMX/PPC fp128 types and MLIR builtin float types.
- Recursive mappings cover `LLVMArrayType`, `IntegerType`, `LLVMFunctionType`, `LLVMPointerType`, `LLVMStructType`, builtin `VectorType`, `LLVMTargetExtType`, and `PtrLikeTypeInterface` with LLVM address-space attrs.
- Identified LLVM struct translation creates an `llvm::StructType`, inserts it in the cache before body translation, and then sets the body to handle recursive references.

## Control Flow
`translateType` first returns cached translations, then uses `TypeSwitch` to dispatch by MLIR type kind. Arrays, functions, vectors, target extension types, and structs recursively translate nested types. Literal structs become anonymous LLVM structs; identified structs create a named LLVM struct and optionally set a translated body unless opaque. `getPreferredAlignment` translates the type and queries `DataLayout::getPrefTypeAlign`.

## Dependencies
The file depends on MLIR LLVM dialect attrs/types, builtin types, LLVM `DataLayout`, `DerivedTypes`, and `TypeSwitch`.

## Integration Points
`ModuleTranslation` owns this translator and exposes `convertType` around it. Dialect operation exporters, constant conversion, attribute conversion, debug/kernel metadata, and data layout queries all depend on these type conversions.

## Risks
`DefaultUnreachable` means unknown or non-LLVM-compatible MLIR types crash in assertions or are invalid by construction. Builtin vector translation asserts `LLVM::isCompatibleVectorType`, so unsupported vector shapes must be legalized before export. `PtrLikeTypeInterface` translation asserts an LLVM address-space attribute and no pointer metadata. Identified struct translation creates new LLVM structs; callers that need lookup by existing LLVM name must use the higher-level conversion cache consistently.

## Test/build signals
Tests should cover all primitive mappings, arrays, functions, opaque/literal/identified structs, fixed and scalable vectors, target extension types, pointer-like types with address spaces, and preferred alignment queries under a data layout. Build failures normally indicate missing LLVM dialect type/attr or LLVM IR type dependencies.
