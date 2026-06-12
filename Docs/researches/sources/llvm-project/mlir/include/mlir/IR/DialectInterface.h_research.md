# Research: sources/llvm-project/mlir/include/mlir/IR/DialectInterface.h

## Purpose
`DialectInterface.h` declares the base model for dialect-level interfaces and collections of those interfaces within an `MLIRContext`.

## Important APIs/Data Structures
- `detail::DialectInterfaceBase<ConcreteType, BaseT>` gives derived interfaces a stable `TypeID` and wires construction to a parent dialect.
- `DialectInterface` stores the owning `Dialect *` and interface `TypeID`; derived interfaces use `DialectInterface::Base<ConcreteType>`.
- `DialectInterfaceCollectionBase` holds registered interfaces for one interface kind in both a lookup set and deterministic ordered vector.
- `DialectInterfaceCollection<InterfaceType>` is the typed public collection API, with `getInterfaceFor` overloads and deterministic iteration.

## Control Flow
Dialects register interface instances with the runtime dialect object. A collection constructed for a context gathers loaded dialects that implement the requested interface type. Clients can look up the interface for a dialect or operation, or iterate all matching interfaces in deterministic order.

## Dependencies
- Includes `TypeID.h`, `DenseSet`, `STLExtras`, and `<vector>`.
- Uses forward-declared `Dialect`, `MLIRContext`, and `Operation`.
- Depends on `Dialect` exposing registered interface lookup and on context state for loaded dialects.

## Integration Points
- Dialect-specific behavior that is not tied to one operation, attribute, or type is usually exposed through a `DialectInterface`.
- `Dialect.h` owns interface registration and lookup; this file defines the base classes used by those APIs.
- Passes and transformations can create a `DialectInterfaceCollection` to query behavior across all loaded dialects.
- Resource blob management, assembly hooks, and other cross-dialect features build on this pattern.

## Risks
- Interface lookup is keyed by dialect pointer; stale collections may not see dialects loaded after collection construction.
- Deterministic iteration depends on maintaining the ordered vector consistently with the lookup set.
- Derived interfaces must use the correct `Base<ConcreteType>` or their `TypeID` will not match lookups.
- Collection construction may surface promised-but-missing interfaces via dialect-level checks in debug builds.

## Test/Build Signals
- C++ compilation verifies derived interface base usage and collection typing.
- Runtime tests should cover interface registration, lookup by dialect and operation, deterministic iteration, and missing-interface behavior.
- Dialect extension tests validate interfaces added after dialect loading.
