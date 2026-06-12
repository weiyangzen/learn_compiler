# Research: sources/llvm-project/mlir/lib/Bindings/Python/Globals.cpp

## Purpose
`Globals.cpp` implements process-wide Python binding registry state for MLIR. `PyGlobals` tracks dialect module import prefixes, loaded dialect modules, registered attribute builders, type/value casters, dialect classes, operation classes, adaptor classes, and traceback-location policy.

## Important APIs/data structures
- `PyGlobals::instance` is a singleton set by the constructor and cleared by the destructor.
- `dialectSearchPrefixes` defaults to the configured `mlir.dialects` package prefix.
- Registry maps include `attributeBuilderMap`, `typeCasterMap`, `valueCasterMap`, `dialectClassMap`, `operationClassMap`, and `opAdaptorClassMap`.
- `loadDialectModule` imports dialect Python modules on demand and records loaded namespaces.
- Registration methods accept `replace`/`allowExisting` controls and store nanobind callables/classes.
- Lookup methods lazily import dialect modules before consulting registry maps.
- `TracebackLoc` settings track enablement, frame limits, explicit/current-location actions, include/exclude file regex sets, and a filename classification cache.

## Control Flow
Registry access is guarded by `nb::ft_lock_guard`. Lookup of dialect-specific entities first derives or receives a dialect namespace, attempts to import the matching module from configured prefixes, then returns an optional registered object. Registration checks for existing entries and either warns, replaces, or throws depending on flags. Traceback file inclusion/exclusion escapes user paths into regex prefixes, invalidates cached regexes, and `isUserTracebackFilename` lazily rebuilds regexes and caches classification results.

## Dependencies
- `IRCore.h` and `Globals.h` define the Python binding core and `PyGlobals` declarations.
- `NanobindUtils.h`, nanobind, and Python C API support imports, callables, warnings, and locks.
- `mlir-c/Bindings/Python/Interop.h` and `mlir-c/Support.h` support Python C API interop and MLIR string/logical primitives.
- C++ regex/string containers support traceback filename filtering.

## Integration Points
This singleton is used throughout MLIR Python bindings for dynamic dialect import, concrete operation class lookup, type/attribute/value downcasting, attribute builder lookup, and traceback-location behavior. Dialect modules register into it when imported; core wrappers query it when creating Python views from raw MLIR handles.

## Risks
- Singleton lifetime matters: callers assume `PyGlobals::get()` is valid.
- Lazy imports are re-entrant, so the code copies search prefixes before import and reacquires locks afterward; changing this can deadlock or invalidate iterators.
- Registry replacement policy must be respected to avoid silently shadowing user dialect classes or casters.
- Traceback filename regexes are built from unordered sets, so ordering should not be semantically significant.
- Cache invalidation must happen whenever include/exclude sets change.

## Test/build signals
Tests should cover dialect lazy loading, duplicate registration behavior with and without replacement, type/value caster lookup after dialect import, operation/adaptor class lookup, attribute builder warnings/errors, and traceback include/exclude filtering. Build failures usually indicate header/API drift in `Globals.h` or nanobind locking/import APIs.
