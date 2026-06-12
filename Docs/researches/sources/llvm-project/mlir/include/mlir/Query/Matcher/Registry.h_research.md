# Research: sources/llvm-project/mlir/include/mlir/Query/Matcher/Registry.h

## Purpose
This header declares the string-keyed matcher registry used by mlir-query. It stores matcher constructor descriptors and exposes a template API for registering typed matcher functions.

## Important APIs/Data Structures
- `ConstructorMap` maps matcher names to `unique_ptr<const internal::MatcherDescriptor>`.
- `Registry::constructors` exposes the registered constructor map for lookup.
- `Registry::registerMatcher` wraps a typed matcher function with `internal::makeMatcherAutoMarshall` and stores the resulting descriptor.
- `registerMatcherDescriptor` is the private insertion point for already-built descriptors.

## Control Flow
Setup code calls `registerMatcher(name, matcherFunction)` for each supported matcher. The template function creates a descriptor that knows how to validate and marshal parser arguments. Query parsing later looks up the name in `constructors()` and invokes the descriptor to build a runtime matcher.

## Dependencies
The header depends on `Marshallers.h`, LLVM `StringMap`, strings, and `MatcherDescriptor`. It relies on marshaller support for both fixed-arity matcher functions and variadic matcher operators.

## Integration Points
The query parser and registry initialization code use this class to connect textual matcher names to C++ constructors. `Marshallers.h` and `VariantValue.h` provide the runtime argument bridge, while `MatchFinder` consumes the final dynamic matcher objects.

## Risks
Name collisions and overwrites must be handled by `registerMatcherDescriptor` implementation policy. Exposing the constructor map by const reference means lookup users depend on registry lifetime. Registration succeeds only for matcher function signatures supported by `makeMatcherAutoMarshall`.

## Test/Build Signals
Tests should cover registering fixed and variadic matchers, lookup by name, duplicate name behavior, construction through descriptors, and failure for unsupported argument signatures. Build signals include query matcher registry initialization.
