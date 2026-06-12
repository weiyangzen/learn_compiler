# Research: sources/ninja/src/edit_distance_test.cc

## Purpose

Tests the edit-distance helper across empty strings, replacement semantics, cutoff semantics, and basic one-character differences.

## Important APIs/Data Structures

Uses gtest-style `TEST` cases calling `EditDistance` with string literals and explicit `allow_replacements`/`max_edit_distance` values.

## Control Flow

The tests assert symmetric empty-string distances, cutoff returning `max + 1`, replacement cost one when enabled, replacement cost two when disabled, and stable behavior for singular/plural target names.

## Dependencies

Depends on `edit_distance.h` and `test.h`.

## Integration Points

Locks down assumptions for any user-facing fuzzy match feature that relies on this helper.

## Risks

Coverage is intentionally narrow and ASCII-oriented; it does not test Unicode, very long strings, or memory pressure.

## Test/Build Signals

Run with the unit test suite; exact integer return values are the primary signal.
