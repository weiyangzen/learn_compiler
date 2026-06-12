# Research: sources/rust-clippy/tests/ui/wildcard_enum_match_arm.rs

## Purpose
Verifies linting of wildcard arms in enum matches when explicit variants would be clearer.

## Important APIs/Data Structures
Primary lint: `clippy::wildcard_enum_match_arm`. Defines enum `Color`, imports auxiliary non-exhaustive `ErrorKind`, uses guards, bindings, or-patterns, primitive `u8`, and local enums.

## Control Flow
`main` matches `Color`, external `ErrorKind`, and local enums. Wildcard or binding catch-alls on enums trigger; complete variant enumeration and primitive matches do not.

## Dependencies
Depends on auxiliary `non-exhaustive-enum.rs`, enum exhaustiveness, and Clippy UI harness.

## Integration Points
Tests behavior with non-exhaustive external enums, guards, hidden private variants, raw identifiers, and non-enum scrutinees.

## Risks
The lint must not demand impossible exhaustive matches for external non-exhaustive enums, but should still catch overly broad arms when variants are knowable.

## Test/Build Signals
`deny` makes every marked wildcard enum arm mandatory in UI output.
