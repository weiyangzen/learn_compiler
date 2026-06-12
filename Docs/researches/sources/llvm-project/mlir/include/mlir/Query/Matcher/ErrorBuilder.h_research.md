# Research: sources/llvm-project/mlir/include/mlir/Query/Matcher/ErrorBuilder.h

## Purpose
This header defines the source-location and error-kind vocabulary used by the mlir-query matcher parser and registry. It provides a single helper for appending structured diagnostics.

## Important APIs/Data Structures
- `SourceLocation` stores one-based-style line and column fields for a query source location.
- `SourceRange` stores start and end locations for an error span.
- `ErrorType` enumerates parser failures and registry failures, including malformed expressions, missing delimiters, unknown matchers, wrong argument counts, and wrong argument types.
- `addError` records an error in a `Diagnostics` object with an error type and extra text fragments.

## Control Flow
Parser or registry code detects an error, builds a `SourceRange`, selects an `ErrorType`, and calls `addError`. The helper receives a `Diagnostics *` sink and a list of `Twine` fragments that provide error-specific context.

## Dependencies
The header depends on LLVM `StringRef`, `Twine`, and initializer lists. It forward-declares `Diagnostics` to keep this interface lightweight.

## Integration Points
`Marshallers.h` uses `addError` when matcher arguments have wrong counts or types. The query parser and matcher registry use the same `ErrorType` enum to produce consistent diagnostics for user-entered matcher expressions.

## Risks
`Twine` values are temporary string expressions, so `addError` must consume them immediately rather than store references. New parser or registry errors should extend `ErrorType` carefully to keep diagnostics stable. A null diagnostics pointer must be handled by the implementation or avoided by callers.

## Test/Build Signals
Tests should cover each parser and registry error category, source range reporting, and diagnostic text assembly with multiple fragments. Build signals are matcher parser and registry code compiling against this shared diagnostic API.
