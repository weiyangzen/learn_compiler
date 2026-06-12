# Research: sources/llvm-project/mlir/include/mlir/Query/Matcher/VariantValue.h

## Purpose
This header defines the dynamically typed value layer used by mlir-query matcher parsing and registry dispatch. It lets parser and factory code pass strings, booleans, signed integers, and dynamically constructed matchers through one value type.

## Important APIs/Data Structures
`ArgKind` classifies supported argument kinds. `VariantMatcher` wraps either a single `DynMatcher` or a variadic matcher operator payload behind a shared payload interface. `VariantValue` is a tagged union with value semantics for strings, matchers, signed integers, booleans, or no value. `ParserValue` adds source text and `internal::SourceRange` context around a parsed `VariantValue`.

## Control Flow
Parser code creates `VariantValue` objects from tokens or matcher calls, checks them with `isString`, `isMatcher`, `isSigned`, or `isBoolean`, and passes them to registry marshalling. `VariantMatcher::getDynMatcher` materializes a `DynMatcher`, including construction of variadic operators from inner matchers. Reset and assignment destroy the active union member before installing another value.

## Dependencies
The header depends on mlir-query matcher internals, `ErrorBuilder.h`, `MatchersInternal.h`, `llvm::StringRef`, `ArrayRef`, `std::optional`, and `std::shared_ptr`.

## Integration Points
It is the central value carrier between the query parser, matcher registry, marshallers, and `MatchQuery`. Type strings are used for diagnostics when matcher factory arguments do not match expected kinds.

## Risks
The union stores pointers for non-trivial members, so copy, assignment, destruction, and reset must stay synchronized. `StringRef` values are non-owning and depend on source lifetime. Null `VariantMatcher` states must be checked before attempting matcher construction.

## Test/Build Signals
Useful tests include parser diagnostics for wrong argument kinds, construction of boolean/signed/string/matcher values, variadic matcher composition, copy/assignment/reset behavior, and source range propagation for parse errors.
