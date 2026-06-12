# Research: sources/llvm-project/mlir/include/mlir/TableGen/CodeGenHelpers.h

## Purpose
This header declares common utilities for MLIR TableGen C++ code generation.

## Important APIs/Data Structures
`strfmt` wraps `llvm::formatv` into `std::string`. `DialectNamespaceEmitter` emits nested namespaces for a dialect through LLVM's namespace helper. `ErrorStreamType` distinguishes diagnostic string contexts. `StaticVerifierFunctionEmitter` uniques repeated constraints and emits static verifier helper functions for operation and pattern generation. `escapeString`, `stringify`, and `buildErrorStreamingString` support safe C++ emission and formatted diagnostics.

## Control Flow
Generators collect constraints from operation or pattern records, emit shared static verifier functions near the top of generated files, and later query generated function names while emitting per-op verifier bodies. Formatting helpers convert TableGen snippets and messages into valid C++ strings or streaming expressions.

## Dependencies
It depends on TableGen constraint, dialect, and format wrappers, LLVM dense maps, map vectors, string extras, record keepers, and LLVM codegen helpers.

## Integration Points
ODS op emitters, pattern emitters, and documentation/code generators use this header to reduce duplicate generated verification code.

## Risks
Only constraints with supported placeholder usage can be uniqued. Generated static function names must be deterministic and unique per output. Error-stream context affects escaping and diagnostic composition.

## Test/Build Signals
Tests should generate multiple ops sharing constraints, verify only one helper is emitted, cover pattern constraints, escaped strings, custom diagnostic placeholders, and deterministic output ordering.
