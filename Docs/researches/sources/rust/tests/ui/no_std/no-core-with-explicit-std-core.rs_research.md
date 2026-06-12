# Research: sources/rust/tests/ui/no_std/no-core-with-explicit-std-core.rs

## Purpose
no_std/no_core compiletest coverage. Source comments identify this as: Test that you can use `#![no_core]` and still import std and core manually. The `#![no_core]` attribute disables the automatic core prelude, but you should still be able to explicitly import both `std` and `core` crates and use types like `Option` normally. It checks compiler behavior when standard runtime assumptions are removed or altered.

## Important APIs/Data Structures
1 `fn` item(s): `main`. feature gates: `no_core`. Key language surfaces: associated types/constants.

## Control Flow
The test exercises method or function calls, moves/assignments, trait object/projection forms.

## Dependencies
Explicit dependencies include `core`, `std`, `std::option::Option::Some`, `#![no_core]`, standard library paths.

## Integration Points
Integrated with UI/link/run tests for no_std, no_core, panic strategy, and platform entry-point behavior. The executable path is expected to run successfully.

## Risks
Platform link conventions, panic strategy, and lang item availability affect whether the test is meaningful. Nightly feature gates make the test sensitive to language feature stabilization or renaming.

## Test/Build Signals
Compiletest directives: `@ run-pass`. No inline `//~` diagnostics are present; success or failure is driven by directives and compilation behavior.
