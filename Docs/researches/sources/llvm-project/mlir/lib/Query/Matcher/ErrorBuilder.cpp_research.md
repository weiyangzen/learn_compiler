# Research: sources/llvm-project/mlir/lib/Query/Matcher/ErrorBuilder.cpp

## Purpose
This file provides a convenience wrapper for adding formatted matcher diagnostics with a list of substitution arguments.

## Important APIs/data structures
The sole function is `internal::addError(Diagnostics *error, SourceRange range, ErrorType errorType, std::initializer_list<llvm::Twine> errorTexts)`. It uses `Diagnostics::ArgStream`.

## Control Flow
The function requests a new diagnostic message from `Diagnostics::addError`, then streams each provided `Twine` argument into the diagnostic argument list in order.

## Dependencies
It includes the public matcher `ErrorBuilder.h`, local `Diagnostics.h`, LLVM `Twine`, and `<initializer_list>`.

## Integration Points
Matcher construction and parser code can use this wrapper when an error type and a fixed set of arguments are easier to express than direct `Diagnostics::addError` streaming.

## Risks
The function assumes `error` is non-null. `Twine` values are converted through `Diagnostics::ArgStream`, which stores string copies, so temporaries are safe after the call. Argument order must match the `$0`, `$1` placeholders expected by `Diagnostics.cpp`.

## Test/build signals
Tests should cover wrapper-generated diagnostics for representative parser and registry errors. Build failures would indicate drift between `ErrorBuilder.h` declarations and this implementation.
