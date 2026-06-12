# Research: sources/llvm-project/mlir/lib/Query/Matcher/Parser.h

## Purpose
This header declares the matcher expression parser interface used by MLIR query tooling.

## Important APIs/data structures
Important declarations include `Parser`, `Parser::TokenKind`, `Parser::Sema`, `Parser::RegistrySema`, `Parser::NamedValueMap`, and static methods `parseMatcherExpression`, `parseExpression`, and `completeExpression`. Private declarations include `CodeTokenizer`, `ScopedContextEntry`, `TokenInfo`, parsing helpers, completion helpers, `contextStack`, and `completions`.

## Control Flow
The header defines the parser contract: tokenize matcher expression text, delegate semantic actions to a `Sema`, resolve constructors through the registry-backed sema, parse generic expressions into `VariantValue`, and optionally convert matcher values into `DynMatcher`. Completion is modeled as parsing with a code-completion offset and using the active matcher-argument context.

## Dependencies
It includes local `Diagnostics.h` and `RegistryManager.h`, plus LLVM array, string map, and string reference headers. Standard memory and vector headers support owned sema and completion storage.

## Integration Points
`Parser.cpp` implements the declarations. Query command code and matcher tests use these static entry points to parse matcher expressions and provide completions. Registry-backed semantic actions connect this parser to registered matcher descriptors.

## Risks
The grammar documented in the header is intentionally simple and does not cover every implementation detail, such as chained `.extract("...")` calls and code completion. The static APIs mutate the input `StringRef` by reference, so callers must account for consumed text behavior.

## Test/build signals
Header-level build signals come from `MLIRQueryMatcher`. Functional tests should validate the declared grammar, named-value behavior, registry sema behavior, and completion API.
