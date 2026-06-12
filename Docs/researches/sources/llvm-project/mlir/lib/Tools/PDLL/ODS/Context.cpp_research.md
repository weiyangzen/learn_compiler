# Research: sources/llvm-project/mlir/lib/Tools/PDLL/ODS/Context.cpp

## Purpose
This file implements the PDLL ODS metadata context, including registration, lookup, and debug printing for dialects, operations, and constraints.

## Important APIs/data structures
Important APIs include `insertAttributeConstraint`, `insertTypeConstraint`, `insertDialect`, `lookupDialect`, `insertOperation`, `lookupOperation`, and `print`. The context owns string maps of dialects and constraints as `std::unique_ptr` values.

## Control Flow
Insertion APIs create metadata objects on first use and return existing entries on repeated registration. Operation insertion splits the operation name at the dialect separator and delegates to the corresponding dialect. Printing sorts maps by name, then emits a structured `ODSContext` dump with dialects, operations, attributes, operands, results, and standalone constraints. Variable-length kinds are rendered as single, optional, or variadic wrappers.

## Dependencies
The file depends on ODS constraint, dialect, and operation headers, LLVM scoped printers, sorting, and raw streams.

## Integration Points
The parser and AST type system use this context to resolve PDLL operation names and constraints against ODS metadata. Code generation uses operation metadata for native C++ classes and result member access.

## Risks
Attribute constraint reinsertion asserts if summary or C++ class differs; type constraint reinsertion currently does not assert equivalent metadata. Operation names are split on `.`, so malformed names can create unexpected dialect keys.

## Test/build signals
Signals include deterministic ODS context dump tests, lookup/insert unit coverage, and parser/codegen tests that rely on ODS operation result and operand metadata.
