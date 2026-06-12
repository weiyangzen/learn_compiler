# Research: sources/llvm-project/mlir/lib/Query/Matcher/VariantValue.cpp

## Purpose
Implements dynamic value containers for the mlir-query matcher system. It bridges parsed query values such as strings, integers, booleans, and matchers into runtime matcher construction.

## Important APIs/data structures
`VariantMatcher::Payload` is the polymorphic base. `SinglePayload` wraps one `DynMatcher`; `VariadicOpPayload` stores a variadic operator and child `VariantMatcher`s. `VariantValue` is a tagged union over `String`, `Matcher`, `Signed`, `Boolean`, and `Nothing`.

## Control Flow
Single matcher creation stores a `DynMatcher` directly. Variadic matcher creation converts child variants to `DynMatcher`s and calls `DynMatcher::constructVariadic`. `VariantValue` copy assignment resets existing storage, switches on source type, and deep-copies heap-backed string or matcher values.

## Dependencies
Depends on `mlir/Query/Matcher/VariantValue.h`, `DynMatcher`, LLVM `interleave`, and standard optional/vector/shared pointer behavior.

## Integration Points
Consumed by matcher parser/marshalling code and by registry construction paths that pass arguments through `ParserValue`/`VariantValue`.

## Risks
`VariantMatcher::getTypeAsString()` currently returns `"<Nothing>"` unconditionally instead of delegating to payload, while `VariadicOpPayload` expects nested type strings. Setter functions for signed/boolean do not call `reset`, so callers must avoid overwriting heap-backed variants with those setters without reset.

## Test/build signals
Matcher parser and registry tests should exercise copy/reset behavior, variadic operators, and type diagnostics. Sanitizer builds would catch union lifetime mistakes.
