# Research: sources/llvm-project/mlir/include/mlir/Query/Matcher/Marshallers.h

## Purpose
This header implements the generic marshalling layer that adapts typed matcher construction functions to the uniform runtime matcher registry interface. It is inspired by clang-query and lets registry code invoke heterogeneous matcher functions through `MatcherDescriptor`.

## Important APIs/Data Structures
- `ArgTypeTraits<T>` maps C++ argument types to `VariantValue` type checks, extraction, `ArgKind`, and best-guess support.
- `MatcherDescriptor` is the abstract registry-facing creator interface.
- `FixedArgCountMatcherDescriptor` stores a function pointer, matcher name, argument kinds, and a marshaller callback.
- `VariadicOperatorMatcherDescriptor` handles variadic matcher combinators such as all-of and any-of.
- `makeMatcherAutoMarshall` builds descriptors for fixed-arity matcher functions and variadic operator matcher functions.

## Control Flow
The registry creates descriptors with `makeMatcherAutoMarshall`. At query evaluation time, descriptor `create` receives parser values, checks argument count and argument types, extracts typed values from `VariantValue`, calls the original matcher constructor function through a reinterpreted function pointer, and wraps the result as a `VariantMatcher`. Variadic descriptors validate matcher arguments and build a variadic operator matcher from inner matchers.

## Dependencies
The header depends on `ErrorBuilder.h`, `VariantValue.h`, LLVM `ArrayRef`, and LLVM strings. It relies on `DynMatcher`, `VariantMatcher`, `ParserValue`, `ArgKind`, and `Diagnostics` from the matcher value layer.

## Integration Points
`Registry::registerMatcher` uses this header to convert typed matcher functions into registry entries. The parser uses descriptor metadata to diagnose argument kinds and create matchers from parsed query syntax. `MatchersInternal.h` supplies the dynamic matcher representation used by the constructed variants.

## Risks
The fixed marshaller uses `reinterpret_cast` between erased and typed function pointers, so the stored signature must exactly match the original matcher function type. Some `ArgTypeTraits` getters return `unsigned` for signed and boolean paths despite the declared C++ type, which should be checked against current implementation expectations. Error text is minimal for wrong type/count cases and may need richer context for user-facing query debugging.

## Test/Build Signals
Tests should cover fixed-arity matcher construction for strings, signed integers, booleans, and nested matchers; wrong argument count/type diagnostics; variadic min/max count checks; and registry creation through `makeMatcherAutoMarshall`. Build signals include matcher registry and query parser compilation.
