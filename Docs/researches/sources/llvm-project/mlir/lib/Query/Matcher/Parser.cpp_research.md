# Research: sources/llvm-project/mlir/lib/Query/Matcher/Parser.cpp

## Purpose
This file implements the recursive parser for MLIR query matcher expressions, including literals, matcher calls, named values, chained extraction, diagnostics, and code completion.

## Important APIs/data structures
Key types are `Parser::TokenInfo`, `Parser::CodeTokenizer`, `Parser::Sema`, `Parser::RegistrySema`, and `Parser::ScopedContextEntry`. Public static APIs implemented here include `parseExpression`, `parseMatcherExpression`, and `completeExpression`. It uses `VariantValue`, `VariantMatcher`, `DynMatcher`, `MatcherCtor`, `ParserValue`, `MatcherCompletion`, `Diagnostics`, and `RegistryManager`.

## Control Flow
`CodeTokenizer` consumes whitespace, comments, punctuation, strings, unsigned numeric literals, booleans, identifiers, invalid characters, and code-completion positions while tracking source ranges. `parseExpressionImpl` dispatches on token kind. Identifier prefixes are resolved first as named values when not followed by `(`, otherwise as matcher calls. Matcher parsing reads comma-separated arguments, supports newlines around arguments, validates closing parentheses, and optionally parses `.extract("name")` chained calls. Registry sema resolves matcher constructors and constructs matchers. Completion uses the context stack to compute accepted argument types and returns matching registry or named-value completions.

## Dependencies
The file depends on `Parser.h`, which brings in diagnostics, registry manager, variant values, and LLVM string containers. It relies on `RegistryManager.cpp` for constructor lookup, matcher construction, completion types, and completion text.

## Integration Points
Query commands call `Parser::parseMatcherExpression` to turn user text into `DynMatcher`. Interactive query tooling calls `completeExpression` for completions. Named values allow previously defined values to participate in matcher expressions.

## Risks
Identifiers accept alphanumeric characters only, so underscores or dialect-like punctuation are not valid matcher identifiers here. Numeric parsing uses unsigned input but stores as signed 64-bit values. The tokenizer sets `true` correctly but appears to set the token text for `true` to `"false"`, which is harmless for value semantics but suspicious for diagnostics/completion. Unknown matcher constructors still parse arguments to produce completions before failing.

## Test/build signals
Tests should cover literals, strings with escapes, comments, newlines, named values, unknown names, missing delimiters, `.extract` chains, completion inside identifiers/arguments, overloaded matcher errors, and trailing code diagnostics.
