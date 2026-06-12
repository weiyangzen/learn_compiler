# Research: sources/llvm-project/mlir/include/mlir/IR/AttributeSupport.h

## Purpose

`AttributeSupport.h` declares support infrastructure for MLIR attributes: abstract registration metadata, storage base classes, storage allocation aliases, and the attribute uniquer used to create, register, and mutate attribute instances.

## Important APIs/Data Structures

- `AbstractAttribute` stores dialect ownership, interface maps, trait checks, immediate sub-element walk/replace hooks, concrete `TypeID`, and a unique attribute name.
- `AttributeStorage` is the aligned base storage class and carries a pointer to its `AbstractAttribute`.
- `DefaultAttributeStorage` aliases storage for singleton/no-parameter attributes.
- `AttributeStorageAllocator` aliases the storage allocator used by the context uniquer.
- `detail::AttributeUniquer` provides `get`, `getWithTypeID`, `mutate`, and `registerAttribute` for parametric and singleton attributes.
- `unwrapForCustomParse` adapts `FailureOr<T>` storage for generated custom parsing.

## Control Flow

Dialects register attributes by creating `AbstractAttribute` metadata and registering the corresponding storage type with the context's storage uniquer. Attribute creation checks in debug builds that the dialect/storage has been registered, then asks the context uniquer for a unique storage instance and initializes its abstract metadata.

Parametric attributes use storage constructor keys and initialization hooks; singleton attributes use a singleton storage type. Mutable attributes route changes through the storage uniquer's `mutate` path.

## Dependencies

The file depends on `MLIRContext`, storage-uniquer support, MLIR types, LLVM `PointerIntPair`, `Twine`, interface maps, dialect metadata, and `TypeID`.

## Integration Points

This is the lower layer behind `Attribute` and all ODS/generated concrete attributes. It connects dialect registration, attribute interfaces, trait queries, sub-element traversal/replacement, MLIRContext uniquing, and generated parser helpers.

## Risks

Creating an attribute before loading/registering its dialect is a fatal error in debug builds and undefined semantically in release expectations. `AbstractAttribute` names are non-owning and must outlive the context. Custom TypeID registration is supported but discouraged because it can diverge from standard type identity patterns.

## Test/Build Signals

Signals include dialect attribute registration tests, singleton and parametric uniquing tests, interface and trait lookup coverage, sub-element hook tests, mutable attribute mutation tests, and generated custom parser tests using `unwrapForCustomParse`.
