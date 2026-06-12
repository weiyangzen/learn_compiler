# Research: sources/ninja/src/string_piece_test.cc

## Purpose
Unit-tests the non-owning `StringPiece` slice type.

## Important APIs/Data Structures
- `StringPiece` constructors, equality operators, `AsString`, iterators, indexing, `size`, `empty`, and `substr`.

## Control Flow
Tests create slices from C strings, `std::string`, explicit pointer/length pairs, empty strings, and substrings, then compare expected size, content, equality, and iteration boundaries.

## Dependencies
Depends on `string_piece.h` and `test.h`.

## Integration Points
Protects assumptions used by lexer and state code that pass non-owning path/name slices.

## Risks
The tests do not intentionally exercise invalid lifetime or fatal `substr` precondition failures. They validate byte slices, not encoding semantics.

## Test/Build Signals
Passing tests indicate basic slice operations remain stable for parser and graph callers.
