# Research: sources/llvm-project/mlir/lib/Query/Matcher/Diagnostics.h

## Purpose
This header declares the diagnostics container used by the MLIR query matcher parser and registry layer.

## Important APIs/data structures
The public type is `mlir::query::matcher::internal::Diagnostics`. It contains nested `ArgStream`, `ContextFrame`, `ErrorContent`, and `ErrorContent::Message`. Public methods are `addError(SourceRange, ErrorType)` and `print(raw_ostream &)`.

## Control Flow
Callers add an error and receive an `ArgStream` for appending text fragments. Later, `print` emits all stored errors. Private helpers `printMessage` and `printErrorContent` define formatting responsibilities implemented in the `.cpp` file.

## Dependencies
The header depends on `ErrorBuilder.h` for `SourceRange` and `ErrorType`, LLVM `ArrayRef`, `StringRef`, `Twine`, raw streams, and standard string/vector containers.

## Integration Points
`Parser.cpp`, `RegistryManager.cpp`, and `ErrorBuilder.cpp` use this type to accumulate errors without immediately writing to an output stream. It is part of the internal matcher namespace, not a broad public diagnostic framework.

## Risks
The context stack is private and currently has no public push/pop API in this header, which limits how much contextual error nesting clients can express. `ArgStream` stores strings by pushing into a vector owned by a message, so it must not outlive the associated `Diagnostics`.

## Test/build signals
Header build coverage comes from all matcher sources including it. Tests should verify that parser and registry failures produce stable formatted strings through this interface.
