# Research: sources/ninja/src/string_piece_util.h

## Purpose
Declares helper functions for working with `StringPiece` slices and ASCII case folding.

## Important APIs/Data Structures
- `SplitStringPiece`, `JoinStringPiece`, `ToLowerASCII`, and `EqualsCaseInsensitiveASCII`.
- Functions operate on `StringPiece` and `std::vector<StringPiece>`.

## Control Flow
Only `ToLowerASCII` is inline: it maps `A-Z` to `a-z` and leaves every other byte unchanged. Other functions are implemented in `string_piece_util.cc`.

## Dependencies
Includes `<string>`, `<vector>`, and `string_piece.h`.

## Integration Points
Tested by `string_piece_util_test.cc` and available to parsing/tool code that needs simple splitting or case-insensitive ASCII comparisons.

## Risks
The utilities do not own split storage. Case handling is intentionally ASCII-only, so Unicode or locale-insensitive expectations would be wrong.

## Test/Build Signals
Unit tests provide direct coverage for all declared helpers.
