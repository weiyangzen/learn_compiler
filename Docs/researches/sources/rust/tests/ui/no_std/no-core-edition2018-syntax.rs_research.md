# Research: sources/rust/tests/ui/no_std/no-core-edition2018-syntax.rs

## Purpose
no_std/no_core compiletest coverage. Source comments identify this as: Test that `#![no_core]` doesn't break modern Rust syntax in edition 2018. When you use `#![no_core]`, you lose the automatic prelude, but you can still get everything back by manually importing `use core::{prelude::v1::*, *}`. This test makes sure that after doing that, things like `for` loops and the `?` operator still work as expected. It checks compiler behavior when standard runtime assumptions are removed or altered.

## Important APIs/Data Structures
3 `fn` item(s): `test_for_loop`, `test_question_mark_operator`, `main`. feature gates: `no_core`; lint attributes: `allow(dead_code, unused_imports)`. Key language surfaces: lifetimes.

## Control Flow
The test exercises loops, method or function calls, borrows/reborrows, trait object/projection forms.

## Dependencies
Explicit dependencies include `core`, `std`, `core::prelude::v1::*`, `core::*`, `#![no_core]`, core library paths.

## Integration Points
Integrated with UI/link/run tests for no_std, no_core, panic strategy, and platform entry-point behavior. The executable path is expected to run successfully.

## Risks
Platform link conventions, panic strategy, and lang item availability affect whether the test is meaningful. Nightly feature gates make the test sensitive to language feature stabilization or renaming.

## Test/Build Signals
Compiletest directives: `@ run-pass`; `@ edition:2018`. No inline `//~` diagnostics are present; success or failure is driven by directives and compilation behavior.
