# Research: sources/llvm-project/mlir/include/mlir/IR/DialectRegistry.h

## Purpose
`DialectRegistry.h` declares the registry used to make dialect allocators, dynamic dialect population callbacks, preload requests, and dialect extensions available to an `MLIRContext`.

## Important APIs/Data Structures
- `DialectAllocatorFunction`, `DialectAllocatorFunctionRef`, and `DynamicDialectPopulationFunction` represent dialect construction/population callbacks.
- `DialectExtensionBase` stores required dialect names, applies an extension once requirements are loaded, and supports cloning.
- `DialectExtension<DerivedT, DialectsT...>` provides typed extension application for a fixed set of dialect classes.
- `DialectRegistry` maps dialect namespace strings to `(TypeID, allocator)` pairs, stores preload-only dialect names, and owns extension instances in a `MapVector`.
- Public registry APIs include `insert`, variadic `insert`, `insertDynamic`, `addDialectToPreload`, `getDialectAllocator`, `appendTo`, `getRegisteredDialectNames`, `getDialectsToPreload`, `preloadSelectDialects`, `applyExtensions`, `addExtension`, `addExtensions`, function-pointer `addExtension`, and `isSubsetOf`.
- `dialect_extension_detail` exposes helpers for promised-interface use, addition, and queries.

## Control Flow
Clients populate a registry with dialect constructors and extensions. The registry is appended to an `MLIRContext` registry or queried by the context when a dialect namespace is requested. Preload-only names record an intent to load later from the context's own registry. Extensions apply when required dialects are loaded, receiving typed dialect pointers through `DialectExtension`.

## Dependencies
- Includes `MLIRContext.h`, `TypeID.h`, LLVM array/map/vector/logical-result utilities, and standard containers.
- Uses `Dialect`, `DynamicDialect`, `InFlightDiagnostic`, and `MLIRContext::getOrLoadDialect`.
- Tight integration with `Dialect.h` is required for promised interface resolution and extension application.

## Integration Points
- Parsers and tools use registries to make dialects available without eagerly loading all dialects.
- Pass pipelines and plugins can append registries and request preload of dialects learned from options.
- Dialect extensions attach interfaces or additional behavior to existing dialects after required dialects are loaded.
- Dynamic dialect registration flows through `insertDynamic` and `DynamicDialectPopulationFunction`.

## Risks
- `insert` constructors must call `MLIRContext::getOrLoadDialect`; otherwise ownership and delayed interface registration are wrong.
- Preload-only names do not provide allocators, so `preloadSelectDialects` can fail if the context registry lacks the dialect.
- Extension IDs must be unique; duplicate extensions are rejected by `try_emplace`.
- Required dialect names control extension timing; missing requirements mean the extension never applies.
- `appendTo` clones extensions and merges preload requests, so extension classes must be safely copy-constructible.

## Test/Build Signals
- C++ compilation validates dialect registration templates and typed extension application.
- Registry tests should cover allocator lookup, duplicate insert behavior, dynamic dialect population, preload success/failure, append/merge behavior, subset checks, and extension application timing.
- Integration tests should parse IR that lazily loads dialects through a registry.
