# Research: sources/ninja/src/string_piece.h

## Purpose
Defines `StringPiece`, a non-owning string slice used to avoid allocations while parsing and storing temporary text spans.

## Important APIs/Data Structures
- Constructors from `std::string`, C string, and `(const char*, size_t)`.
- Equality/inequality compare byte ranges.
- `AsString`, iterators, `operator[]`, `size`, `empty`, and `substr`.
- Public fields `str_` and `len_` expose the slice.

## Control Flow
Methods are inline. `substr` checks that the start position does not exceed length, clamps count to the remaining range, and returns another non-owning slice.

## Dependencies
Includes `<string>`, `<string.h>`, and `util.h` for `Fatal`.

## Integration Points
Used by lexer, parser, state node lookup, string utilities, and path canonicalization code to pass slices without copying.

## Risks
No ownership or lifetime tracking: callers must keep backing memory alive. Public fields allow invalid slices. `empty` returns `size_t` instead of `bool`, though used as truthy.

## Test/Build Signals
`string_piece_test.cc` covers construction, equality, string conversion, iteration, indexing, and substrings.
