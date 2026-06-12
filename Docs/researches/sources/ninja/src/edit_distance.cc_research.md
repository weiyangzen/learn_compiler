# Research: sources/ninja/src/edit_distance.cc

## Purpose

Implements a small Levenshtein edit-distance helper used for string similarity with optional replacement operations and early cutoff.

## Important APIs/Data Structures

Exports `EditDistance(const StringPiece&, const StringPiece&, bool allow_replacements, int max_edit_distance)` using a single `std::vector<int>` dynamic-programming row.

## Control Flow

The function initializes the cost row for the second string, scans the first string row by row, updates insertion/deletion/replacement costs, tracks the best value in the current row, and returns `max_edit_distance + 1` when the cutoff is exceeded.

## Dependencies

Depends on `edit_distance.h`, `string_piece.h`, `<algorithm>`, and `<vector>`.

## Integration Points

Can be used anywhere Ninja needs fuzzy command or target name matching without owning string storage.

## Risks

Runtime is O(m*n) unless the cutoff exits early. The cutoff is row-best based, so callers must interpret `max + 1` as over-threshold rather than exact distance.

## Test/Build Signals

Covered by `edit_distance_test.cc` for empty inputs, replacement policy, cutoff behavior, and basic near-equality cases.
