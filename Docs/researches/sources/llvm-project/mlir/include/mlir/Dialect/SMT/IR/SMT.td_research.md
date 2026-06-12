# Research: sources/llvm-project/mlir/include/mlir/Dialect/SMT/IR/SMT.td

## Purpose
Umbrella TableGen file for the SMT dialect IR definitions.

## Important APIs/Data Structures
Includes core op base plus SMT attributes, dialect, types, generic ops, array ops, bit-vector ops, and integer ops. It acts as the single root for dialect generation.

## Control Flow
There is no direct operation control flow in this file. TableGen inclusion order makes attributes/types available before operation families that reference them.

## Dependencies
Depends on `SMTAttributes.td`, `SMTDialect.td`, `SMTTypes.td`, `SMTOps.td`, `SMTArrayOps.td`, `SMTBitVectorOps.td`, and `SMTIntOps.td`.

## Integration Points
Used by the SMT IR CMake file as the target definitions root for generating dialect, op, attr, enum, and documentation outputs.

## Risks
As an umbrella, it can accidentally couple unrelated SMT operation families. Removing or reordering includes may break predicates or op definitions that depend on prior type/attribute declarations.

## Test/Build Signals
TableGen generation from `SMT.td` is the build signal. Dialect tests should parse/print constructs from all included operation families to ensure the root file covers the intended surface.
