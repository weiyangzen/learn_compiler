# Research: sources/llvm-project/orc-rt/lib/executor/SimpleSymbolTable.cpp

## Purpose
Implements the `SimpleSymbolTable` merge, unique-add, lookup, and duplicate-definition diagnostics.

## Important APIs and Data Structures
Key methods are `makeIncompatibleDefsError`, `add`, `addUnique` overloads, and `lookup`.

## Control Flow
`add` inserts or overwrites symbols from ranges or other tables. `addUnique` first checks whether an existing name maps to a different address and returns an error on conflict. `lookup` walks requested names and returns addresses or an error naming the missing symbol.

## Dependencies
Depends on `SimpleSymbolTable.h`, `iterator_range`, and standard algorithms.

## Integration Points
Used by bootstrap default symbol construction and SPSCI service registration helpers. It is the backing store for symbols consumed by controller/bootstrap code.

## Risks
Risks include accepting accidental overwrites through the non-unique path, poor diagnostics for duplicated function addresses, and callers assuming stable iteration order from an unordered map.

## Test and Build Signals
Signals are bootstrap and SPSCI registration tests that detect duplicate or missing symbols, plus any dedicated SimpleSymbolTable tests in the broader ORC-RT suite.
