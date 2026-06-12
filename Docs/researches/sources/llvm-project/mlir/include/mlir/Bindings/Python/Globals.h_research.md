# Research: sources/llvm-project/mlir/include/mlir/Bindings/Python/Globals.h

## Purpose
This header declares process-global state for the MLIR Python extension. It manages dialect module loading, registered Python classes for dialects/operations/adaptors, custom attribute builders, type and value casters, traceback-location policy, and dynamic TypeID allocation.

## Important APIs/Data Structures
`PyGlobals` is a singleton exposed by `get()`. It stores dialect search prefixes, loaded dialect namespaces, maps for dialect classes, operation classes, operation adaptor classes, attribute builders, type casters, and value casters. Most access is protected by `nanobind::ft_mutex`.

Registration APIs include `registerAttributeBuilder`, `registerTypeCaster`, `registerValueCaster`, `registerDialectImpl`, `registerOperationImpl`, and `registerOpAdaptorImpl`. Lookup APIs include `lookupAttributeBuilder`, `lookupTypeCaster`, `lookupValueCaster`, `lookupDialectClass`, `lookupOperationClass`, and `lookupOpAdaptorClass`.

`TracebackLoc` stores options controlling generated Python traceback locations: enablement, frame limit, include/exclude file patterns, explicit-location policy, and current-location composition policy.

`TypeIDAllocator` wraps `MlirTypeIDAllocator`, owns/destroys it, supports move construction, and provides `allocate`.

## Control Flow
Extension initialization creates or accesses the `PyGlobals` singleton. Dialect-specific Python modules register classes and builders. Lookup of dialect or operation classes may first call `loadDialectModule`, which searches configured module prefixes and records attempted dialect loads to avoid repeated imports.

Type and value downcasting consult registered type/value caster maps by `MlirTypeID`, with dialect information available for fallback behavior. Traceback location helpers check configured include/exclude sets and lazily rebuild regex caches when file pattern sets change.

## Dependencies
The header includes standard optional, regex, string, unordered map/set, and vector utilities. It depends on `mlir-c/IR.h`, `mlir-c/Support.h`, and `mlir/Bindings/Python/NanobindUtils.h`. It uses `nanobind::object`, `nanobind::callable`, `nanobind::ft_mutex`, MLIR C API `MlirTypeID`, `MlirDialect`, and `MlirTypeIDAllocator`.

## Integration Points
`IRCore.h` and concrete type/attribute/value wrappers register casters through `PyGlobals`. Dialect extension modules use registration APIs to make generated Python classes discoverable. Operation creation and downcasting use operation/adaptor class lookups. Location construction code can consult `TracebackLoc` to synthesize source locations from Python call stacks.

## Risks
The singleton is shared across the Python extension and must remain thread-safe, especially because lookups can trigger Python imports and re-enter registration paths. Duplicate registration behavior depends on `replace` and `allow_existing` flags. Traceback include/exclude regex caches must be invalidated correctly. Dynamically allocated TypeIDs must remain stable for the lifetime of the process.

## Test/Build Signals
Tests should cover singleton access, search-prefix mutation, idempotent dialect module loading, duplicate registration policies, lookup with lazy imports, type/value caster registration and replacement, traceback frame-limit and include/exclude behavior, explicit/current location policies, and TypeID allocation lifetime.
