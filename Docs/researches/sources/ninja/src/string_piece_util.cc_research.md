# Research: sources/ninja/src/string_piece_util.cc

## Purpose
Implements utility operations over non-owning `StringPiece` lists: splitting, joining, and ASCII case-insensitive comparison.

## Important APIs/Data Structures
- `SplitStringPiece(StringPiece, char)` returns non-owning pieces over the original input.
- `JoinStringPiece` copies pieces into a new `std::string` with separators.
- `EqualsCaseInsensitiveASCII` compares same-length strings using `ToLowerASCII`.

## Control Flow
Split pre-counts separators to reserve vector capacity, then repeatedly finds the separator and pushes slices including empty fields. Join computes exact reserve size and appends pieces with separators. Case-insensitive comparison rejects unequal lengths first and then compares lowered bytes.

## Dependencies
Depends on `string_piece_util.h`, STL algorithms, strings, and vectors.

## Integration Points
Provides small reusable helpers for code that needs allocation-light parsing or ASCII-insensitive matching.

## Risks
Split results are invalid if the source buffer dies. Case folding is ASCII-only by design and should not be used for locale-sensitive comparisons.

## Test/Build Signals
`string_piece_util_test.cc` covers split edge cases, joining, lowercase conversion, and ASCII-insensitive equality.
