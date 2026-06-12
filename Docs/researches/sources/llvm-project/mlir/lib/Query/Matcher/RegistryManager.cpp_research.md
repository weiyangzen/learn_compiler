# Research: sources/llvm-project/mlir/lib/Query/Matcher/RegistryManager.cpp

## Purpose
This file implements matcher registry lookup, completion metadata construction, and matcher construction for MLIR query matchers.

## Important APIs/data structures
Key APIs are `Registry::registerMatcherDescriptor`, `RegistryManager::lookupMatcherCtor`, `getAcceptedCompletionTypes`, `getMatcherCompletions`, and `constructMatcher`. Important types include `Registry`, `MatcherDescriptor`, `MatcherCtor`, `ArgKind`, `MatcherCompletion`, `VariantMatcher`, `DynMatcher`, `ParserValue`, and `Diagnostics`.

## Control Flow
Registration asserts that a matcher name is not already present and stores the descriptor. Lookup checks the registry constructor map. Completion type computation starts with top-level `Matcher`, then walks context entries and adds argument kinds accepted by each active matcher position. Completion text generation iterates registered matchers, gathers argument kinds for acceptable matcher contexts, builds human-readable declarations, and chooses typed text such as `name(` or `name("`. Matcher construction calls the descriptor, optionally sets an extraction/binding function name on a single dynamic matcher, and reports a not-bindable error for non-single matcher results.

## Dependencies
The file includes local `RegistryManager.h` and public `mlir/Query/Matcher/Registry.h`, plus standard `set` and utility headers. It relies on matcher descriptor interfaces declared elsewhere in the matcher library.

## Integration Points
`Parser::RegistrySema` delegates matcher lookup, construction, and completions to this file. Registry population by matcher definitions feeds both parsing and completion.

## Risks
Duplicate registration is an assertion, so release behavior depends on assertion configuration. Completion generation assumes argument kind vectors are populated before indexing when deciding whether to insert an opening quote. Binding via `.extract` only works when the constructed variant resolves to a single `DynMatcher`.

## Test/build signals
Tests should cover duplicate registration in debug builds, lookup misses, completion declarations for fixed and variadic matchers, accepted types in nested argument contexts, string-argument completion text, successful extraction binding, and not-bindable diagnostics.
