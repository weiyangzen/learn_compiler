# Research: sources/llvm-project/mlir/include/mlir/Dialect/SMT/IR/SMTAttributes.td

## Purpose
Defines SMT dialect-specific attributes.

## Important APIs/Data Structures
Declares `BitVectorAttr` with mnemonic `bv`, typed attribute interface methods, APInt parameter storage, custom assembly format, verifier declaration, builders from string or integer/width, and `getValueAsString(bool prefix = true)`.

## Control Flow
The attribute is declarative. Construction flows through generated/custom builders and verifier; printing/parsing use a custom assembly format with mandatory explicit bit-vector type suffix.

## Dependencies
Includes SMT dialect definitions, enum attribute support, and builtin attribute interfaces.

## Integration Points
Used by SMT bit-vector constants and any operation or exporter needing SMT-LIB formatted bit-vector literals.

## Risks
The bit width must be greater than zero, and integer literals must fit the associated bit-vector type. Custom printing must preserve unambiguous type suffixes for round-trip parsing.

## Test/Build Signals
TableGen attr generation and C++ implementation compilation are build signals. Tests should cover binary/hex-like SMT-LIB string rendering, invalid widths, builder overloads, and parser/printer round trips such as `#smt.bv<5> : !smt.bv<4>`.
