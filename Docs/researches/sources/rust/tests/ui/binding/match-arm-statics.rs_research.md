# Research: sources/rust/tests/ui/binding/match-arm-statics.rs

## Purpose

`sources/rust/tests/ui/binding/match-arm-statics.rs` is a run-pass regression for pattern binding, match typing, destructuring, guards, and name resolution, centered on match arm statics. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `issue_6533`, `action_to_str`, `issue_13626`, `issue_14576`, `issue_13731`, `issue_15393`, `main`.
- structs: `NewBool`, `Foo`, `InputState`, `Flags`.
- enums: `Direction`, `EnumWithStructVariants`, `C`, `G`, `A`.
- constants/statics: `TRUE_TRUE`, `NONE`, `EAST`, `NEW_FALSE`, `STATIC_FOO`, `VARIANT2_NORTH`, `RELEASE`, `PRESS`, `REPEAT`, `str`, and 8 more.
- type aliases: `Foo`.
- attributes/features: `allow(dead_code)`, `derive(PartialEq, Eq)`, `derive(Copy, Clone, PartialEq, Eq)`.

## Control flow

The test is organized around entry through `main`, match arm selection. Representative calls or macros include `allow`, `derive`, `NewBool`, `Variant1`, `InputState`, `issue_6533`, `action_to_str`, `assert_eq`, `issue_13626`, `unreachable`, and 7 more. Successful execution and assertions confirm the intended accepted behavior.

## Dependencies

imports `glfw::{RELEASE, PRESS, REPEAT}`.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.

## Risks

runtime assertions must continue to exercise the intended compiler behavior instead of being optimized away pattern usefulness and binding-mode changes can silently change the scenario

## Test/build signals

compiletest directives: `run-pass`, `compile-flags: -g`; runtime assertions are present.
