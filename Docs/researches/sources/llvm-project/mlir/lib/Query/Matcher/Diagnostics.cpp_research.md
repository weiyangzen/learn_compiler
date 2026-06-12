# Research: sources/llvm-project/mlir/lib/Query/Matcher/Diagnostics.cpp

## Purpose
This file implements diagnostic accumulation and formatting for MLIR query matcher parsing and registry errors.

## Important APIs/data structures
Key APIs are `Diagnostics::ArgStream::operator<<`, `Diagnostics::addError`, and `Diagnostics::print`. Internal data structures are `ErrorContent`, `ContextFrame`, and `Message`, each carrying `SourceRange`, `ErrorType`, and formatted argument strings.

## Control Flow
`addError` appends a new error content, copies the current context stack, creates a message with range/type, and returns an argument stream for appending substitution values. Printing emits each error separated by blank lines. Single-message errors print directly; multi-message errors are labeled as candidates. Formatting expands `$0`, `$1`, and similar placeholders from `errorTypeToFormatString`.

## Dependencies
The file depends on `Diagnostics.h` and `mlir/Query/Matcher/ErrorBuilder.h`. It uses LLVM string references, twines, and raw streams.

## Integration Points
The matcher parser and registry manager call `Diagnostics::addError` to report parse failures, unknown matchers, wrong argument counts/types, and bindability issues. `ErrorBuilder.cpp` provides a small wrapper around this API.

## Risks
Only placeholders with one digit are supported. Missing arguments print as `<Argument_Not_Provided>`. Some context-stack support exists in the data model but this implementation does not print context frames, so richer context would need additional code.

## Test/build signals
Tests should cover every `ErrorType`, line/column prefixes, multiple candidate messages, missing substitution arguments, and formatting without a source range. Build validates the enum switch remains exhaustive.
