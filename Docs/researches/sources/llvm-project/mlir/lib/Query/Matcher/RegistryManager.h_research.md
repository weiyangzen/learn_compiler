# Research: sources/llvm-project/mlir/lib/Query/Matcher/RegistryManager.h

## Purpose
Declares the static `RegistryManager` facade used by mlir-query matcher parsing to look up matcher descriptors, compute completion candidates, and construct a `VariantMatcher` from parsed arguments.

## Important APIs/data structures
`MatcherCtor` aliases `const internal::MatcherDescriptor *`. `MatcherCompletion` carries completion insertion text and a human-readable matcher declaration. `RegistryManager` exposes `lookupMatcherCtor`, `getAcceptedCompletionTypes`, `getMatcherCompletions`, and `constructMatcher`.

## Control Flow
This header has no implementation flow. Its API implies parser flow: resolve a matcher name in a `Registry`, infer accepted argument kinds from parser context, emit completions, then marshal parsed `ParserValue` arguments into a concrete `VariantMatcher`.

## Dependencies
Depends on query matcher diagnostics, marshalling, registry, variant values, and LLVM ADT containers/string types.

## Integration Points
Used by matcher parser internals that need a generic name-to-constructor bridge independent of individual matcher implementations.

## Risks
Because construction reports through `internal::Diagnostics *`, callers must pass accurate `SourceRange` and argument data or diagnostics will be misleading.

## Test/build signals
Covered by mlir-query matcher parsing/completion tests and by successful builds of matcher registry code that includes this declaration.
