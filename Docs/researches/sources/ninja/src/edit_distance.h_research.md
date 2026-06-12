# Research: sources/ninja/src/edit_distance.h

## Purpose

Declares the edit-distance utility used by callers that compare `StringPiece` values without copying.

## Important APIs/Data Structures

The single API is `int EditDistance(const StringPiece& s1, const StringPiece& s2, bool allow_replacements = true, int max_edit_distance = 0)`.

## Control Flow

The header provides defaults for replacement allowance and no cutoff; implementation details are isolated in the `.cc` file.

## Dependencies

Depends only on `string_piece.h`.

## Integration Points

Provides a reusable helper for parser/UI code that needs typo tolerance or similarity scoring.

## Risks

Callers must pass valid `StringPiece` lifetimes and understand that a nonzero cutoff can produce a sentinel distance rather than the exact value.

## Test/Build Signals

Compile signal is inclusion by implementation/tests; behavior is validated by `edit_distance_test.cc`.
