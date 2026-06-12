# Research: sources/llvm-project/mlir/include/mlir/Dialect/LLVMIR/LLVMTypes.td

## Purpose
This TableGen file defines non-trivial LLVM dialect types. It describes array, function, struct, pointer, target extension, x86 AMX, and PPC FP128 types, along with their parameters, assembly formats, builders, verification hooks, storage behavior, and type interfaces.

## Important APIs/Data Structures
The base class `LLVMType` wraps `TypeDef<LLVM_Dialect, ...>`. `LLVMArrayType` stores an element type and element count and implements data-layout and destructurable type interfaces. `LLVMFunctionType` stores a single return type, parameter array, and vararg bit. `LLVMStructType` supports literal and identified structs, mutable identified bodies, packedness, opacity, custom storage, data-layout compatibility, and destructurable element access.

`LLVMPointerType` stores an address space and implements data-layout methods plus `VectorElementTypeInterface`. `LLVMTargetExtType` stores a target extension name, type parameters, and integer parameters, and exposes properties such as zero-initializer support, global-variable eligibility, and memory-operation support. `LLVMX86AMXType` models AMX tile registers. `LLVMPPCFP128Type` implements `FloatTypeInterface` for IBM double-double semantics.

## Control Flow
The file drives generated C++ type classes. Verification declarations are generated for array and function types, while struct type verification and mutation are exposed through extra declarations and custom storage. Assembly formats use custom directives such as `PrettyLLVMType`, `FunctionTypes`, and `ExtTypeParams`. Builders infer context from component types or provide custom pointer/struct constructors.

## Dependencies
The file includes `LLVMOpBase.td`, `AttrTypeBase.td`, builtin type interfaces, data-layout interfaces, and memory-slot interfaces. It depends on `LLVM_Dialect` and on C++ storage classes declared in `LLVMTypes.h`, especially `LLVMStructTypeStorage`. It also depends on MLIR interface contracts for data layout, destructuring, vector element typing, and floating-point semantics.

## Integration Points
These type definitions are consumed by LLVM operation constraints in `LLVMOpBase.td`, `LLVMOps.td`, and `LLVMIntrinsicOps.td`. They integrate with data-layout queries for arrays, structs, and pointers; memory slot destructuring for aggregate types; LLVM-compatible parsing/printing; and verifier logic for globals, loads/stores, atomics, GEPs, function signatures, and intrinsic overload resolution.

## Risks
Mutable identified structs are the most delicate area: body setting, opacity, packedness, and name uniqueness must avoid races and inconsistent recursive definitions. Function types must preserve LLVM's single-result or void-result model despite MLIR's general multi-result functions. Pointer address-space defaults and data-layout behavior affect many operations. Target extension properties can incorrectly allow or forbid globals, zeroinitializers, or memory operations if not synchronized with LLVM target semantics.

## Test/Build Signals
TableGen and generated C++ builds should catch missing interface methods, storage mismatches, and invalid builders. Type parser/printer tests should cover array, function, literal struct, identified struct, opaque struct, pointer address spaces, target extension parameters, x86 AMX, and PPC FP128. Verifier tests should cover invalid array elements, invalid function argument/result types, struct mutation and opacity rules, pointer data-layout compatibility, and target extension memory/global restrictions.
