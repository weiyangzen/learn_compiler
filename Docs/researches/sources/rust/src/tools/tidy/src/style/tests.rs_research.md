# Research: sources/rust/src/tools/tidy/src/style/tests.rs

## Purpose

This file tests the magic-constant detector in `style.rs`, especially constants that can be written in decimal or hex-like letter/digit substitutions.

## Important APIs and Data Structures

The test imports `super::*` and calls `contains_problematic_const`. It uses generated numeric strings and formatted hex fragments to exercise the precomputed problematic-constant set.

## Control Flow

`test_contains_problematic_const` asserts that several known encodings are detected and that a nonmatching numeric value is ignored.

## Dependencies

It depends on the lazy problematic-constant generation in `style.rs`, including `ROOT_PROBLEMATIC_CONSTS`, `LETTER_DIGIT`, and case-insensitive matching behavior.

## Integration Points

The test module is included only in style unit tests through `#[cfg(test)]`. It protects a performance-sensitive text check that is otherwise hard to validate through whole-repository tidy runs.

## Risks

Coverage is limited to the problematic-constant helper and does not test line filtering or path exemptions in the full style check. If the problematic constant list changes, expected examples may need updating.

## Test and Build Signals

Run tidy crate unit tests or specifically the style test. A failure means the magic-constant detector changed its matching behavior.
