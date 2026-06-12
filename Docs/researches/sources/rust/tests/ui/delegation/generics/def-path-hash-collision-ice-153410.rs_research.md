# Research: sources/rust/tests/ui/delegation/generics/def-path-hash-collision-ice-153410.rs

## Purpose
This negative regression test guards against a delegation ICE involving complex generic paths and def-path hash collision handling.

## Important APIs/Data Structures
The file enables many iterator-related features, then attempts `impl Iterator { reuse< < <for<'a> fn()>::Output>::Item as Iterator>::*; }`, which is intentionally nonsensical.

## Control Flow
Compilation diagnoses `impl Iterator` as using a trait where a type is expected and reports invalid associated type delegation.

## Dependencies
It uses edition 2024, `fn_delegation`, deduplicated diagnostics, HRTB function type syntax, associated type paths, and many iterator feature gates.

## Integration Points
The test stresses parser/lowering and diagnostic paths for malformed generic delegation selectors.

## Risks
Simplifying the path may remove the original hash-collision regression trigger.

## Test/Build Signals
Expected signal is compile failure with E0782 and associated type/ambiguity diagnostics, not an ICE.
