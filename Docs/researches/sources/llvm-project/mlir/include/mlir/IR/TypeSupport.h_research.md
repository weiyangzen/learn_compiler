# Research: sources/llvm-project/mlir/include/mlir/IR/TypeSupport.h

## Purpose
Declares support machinery for registered MLIR types: abstract metadata, storage base classes, allocation, uniquing, and mutation hooks.

## Important APIs and Data Structures
`AbstractType` stores dialect, interface map, trait predicate, sub-element walk/replace callbacks, `TypeID`, and name. `TypeStorage` is the base storage object linked to an `AbstractType`. `DefaultTypeStorage` is the singleton-storage alias. `TypeStorageAllocator` aliases the storage uniquer allocator. `detail::TypeUniquer` provides `get`, `getWithTypeID`, `mutate`, and registration helpers.

## Control Flow
Dialects register type metadata through `AbstractType::get`. Type construction calls `TypeUniquer`, which checks storage initialization in debug builds, initializes new storage with the abstract descriptor, and returns the uniqued wrapper. Mutation routes to storage mutation support for mutable types.

## Dependencies
Depends on `MLIRContext`, `StorageUniquerSupport`, LLVM `Twine`, MLIR dialects, interface maps, and TypeID infrastructure.

## Integration Points
Used by `Types.h` and every concrete type class generated or hand-written for dialects. Dialect initialization must register types before clients create them.

## Risks
Creating an unregistered type is a fatal debug error. Type names are not owned by the context and must outlive it. Mutable components must not affect uniquing keys or type identity will become inconsistent.

## Test and Build Signals
Tests should cover dialect type registration, singleton and parametric uniquing, trait/interface lookup, sub-element replacement, and mutable type mutation. Debug builds are important because they catch uninitialized storage uniquers.
