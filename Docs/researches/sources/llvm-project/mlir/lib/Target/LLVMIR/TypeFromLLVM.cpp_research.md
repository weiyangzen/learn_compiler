# Research: sources/llvm-project/mlir/lib/Target/LLVMIR/TypeFromLLVM.cpp

## Purpose
This file translates LLVM IR types into MLIR LLVM dialect and compatible builtin types. It is used by LLVM IR import paths to represent LLVM type structure inside MLIR.

## Important APIs/data structures
- `LLVM::TypeFromLLVMIRTranslator` is the public wrapper with `translateType(llvm::Type *)`.
- `detail::TypeFromLLVMIRTranslatorImpl` holds the MLIR context, an `importStructsAsLiterals` policy flag, and a `DenseMap<llvm::Type *, Type>` cache.
- Primitive translations cover void, half, bfloat, float, double, fp128, x86 fp80, x86 AMX, PPC fp128, label, metadata, and token.
- Parametric translations cover arrays, functions, integers, opaque pointers with address space, structs, fixed/scalable vectors, and target extension types.
- Identified structs are imported as opaque, literal, or newly identified MLIR LLVM struct types depending on LLVM type state and `importStructsAsLiterals`.

## Control Flow
`translateType` checks the cache, dispatches through `llvm::TypeSwitch`, stores the result, and returns it. Array/function/vector/target-extension translations recursively translate element, parameter, or type-parameter types. Struct translation either builds a literal struct, an opaque identified struct, or a new identified struct with translated body; identified non-opaque structs are inserted into the cache before return to stop recursion and preserve identity.

## Dependencies
The implementation depends on MLIR LLVM dialect types, builtin integer/float/vector types, `MLIRContext`, and LLVM IR `Type`, `DerivedTypes`, and `TypeSwitch`.

## Integration Points
This translator is the type half of LLVM IR import and complements `TypeToLLVM.cpp`. It is used wherever LLVM modules or values are imported into MLIR LLVM dialect form, including import code that needs stable struct identity and target extension type support.

## Risks
The code assumes all non-dispatched primitive LLVM types are known and ends in `llvm_unreachable` for unsupported primitives. LLVM opaque pointer semantics mean pointer element types are not represented, only address spaces. Struct name uniqueness differs between LLVM and MLIR, so the implementation intentionally uses `getNewIdentified` instead of name lookup for non-literal imported structs. Recursive typed-pointer-era structures are largely obsolete with opaque pointers but the cache remains important for identified struct identity.

## Test/build signals
Tests should check round-tripping of primitive types, arrays, function signatures, fixed/scalable vectors, target extension types, opaque and non-opaque structs, and the `importStructsAsLiterals` mode. Build signals include successful linkage to MLIR LLVM type definitions and LLVM derived type APIs.
