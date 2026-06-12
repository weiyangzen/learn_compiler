# Research: sources/ninja/src/string_piece_util_test.cc

## Purpose
Unit-tests string-piece utility helpers for splitting, joining, ASCII lowercasing, and case-insensitive equality.

## Important APIs/Data Structures
- `SplitStringPiece`, `JoinStringPiece`, `ToLowerASCII`, and `EqualsCaseInsensitiveASCII`.
- Test vectors of `StringPiece` validate empty fields and separator behavior.

## Control Flow
Split tests cover empty input, no separator, leading/trailing separators, repeated separators, and multi-field strings. Join tests cover empty and multi-element lists. Lower/equality tests verify ASCII-only case conversion.

## Dependencies
Depends on `string_piece_util.h` and `test.h`.

## Integration Points
Protects helper behavior for any parser or tool code using allocation-light string processing.

## Risks
Tests intentionally do not cover lifetime hazards because those are caller responsibilities. Non-ASCII behavior is only implicitly pass-through.

## Test/Build Signals
Passing tests confirm utility behavior remains deterministic for edge cases around empty pieces and ASCII comparisons.
