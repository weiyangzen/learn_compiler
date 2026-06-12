# Research: sources/llvm-project/mlir/include/mlir/IR/StorageUniquerSupport.h

## Purpose

`StorageUniquerSupport.h` defines helper templates for MLIR attribute/type-like storage users backed by `StorageUniquer`. It centralizes trait plumbing, interface attachment, uniqued construction, checked construction diagnostics, sub-element walking/replacement hooks, and mutable storage support.

## Important APIs/Data Structures

- `detail::getDefaultDiagnosticEmitFn` creates diagnostic callbacks from an `MLIRContext *` or `Location`.
- `StorageUserTraitBase<ConcreteType, TraitType>` lets storage-user traits recover the concrete instance.
- `StorageUserTrait::IsMutable` marks a storage user as mutable when its impl supports mutation.
- `storage_user_base_impl::hasTrait<Traits...>(TypeID)` checks a trait ID against a pack of traits.
- `StorageUserBase<ConcreteT, BaseT, StorageT, UniquerT, Traits...>` is the main CRTP base for uniqued storage users.
- `StorageUserBase` exposes `Base`, `ImplType`, `HasTraitFn`, `getTypeID`, `classof`, `getInterfaceMap`, `getHasTraitFn`, sub-element walk/replace function factories, `attachInterface`, `get`, `getChecked`, `getFromOpaquePointer`, and `getImpl`.
- Protected `mutate` forwards to the uniquer and requires the mutable trait.
- Default `verifyInvariants` returns success.

## Control Flow

Concrete attribute/type classes derive from `StorageUserBase`. `get()` first verifies invariants with an assert-only diagnostic path, then asks the uniquer for a canonical instance. `getChecked()` verifies invariants with a real diagnostic callback and returns a null object on failure. Interface attachment looks up the registered abstract type/attribute by `TypeID` in a context, resolves promised interfaces, checks target compatibility, and inserts interface models.

Trait checks are generated as a function pointer over `TypeID`. Sub-element walk and replace hooks cast the generic instance to the concrete type and call detail implementations. Mutation is available only when the concrete type has the `IsMutable` trait and delegates to `UniquerT::mutate`.

## Dependencies

The file includes MLIR sub-element utilities, dialect registry, interface support, storage uniquer, and type ID support. It also includes LLVM function extras. It forward declares `InFlightDiagnostic`, `Location`, and `MLIRContext`.

## Integration Points

- MLIR `Attribute` and `Type` infrastructure use this pattern for concrete storage-backed classes.
- Dialect registration provides abstract type/attribute records that `attachInterface` mutates.
- Interface models integrate through `InterfaceMap`.
- Dialect extension promised-interface bookkeeping is resolved during interface attachment.
- Sub-element traversal integrates with attribute/type replacement and walking infrastructure.

## Risks

- `get()` asserts on invalid invariants rather than returning failure; externally supplied or user-facing data should use `getChecked()`.
- `attachInterface` aborts if the concrete type/attribute is not registered in the context.
- External interface models must target the correct concrete/base type or fail static assertions.
- Mutation does not change the unique key; mutable storage must be designed so this remains valid.
- The default `verifyInvariants` accepts everything, so concrete classes must override it when construction constraints matter.

## Test/Build Signals

This C++ header is guarded by `MLIR_IR_STORAGEUNIQUERSUPPORT_H`. Build coverage comes from compiling concrete attributes/types, dialect registration, interface attachment, and storage uniquing. Tests should exercise `get`/`getChecked`, invariant diagnostics, interface attachment including promised interfaces, trait detection, sub-element walking/replacement, mutable storage behavior, and opaque-pointer reconstruction.
