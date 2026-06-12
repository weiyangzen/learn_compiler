# Research: sources/rust/src/tools/clippy/tests/ui/if_same_then_else.rs

## Purpose
This Clippy UI test fixture exercises if/else arms with identical bodies. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. Source comments/directives highlight cases such as: Different NaNs; Issue #2423. This was causing an ICE.; a more obvious reproducer that shows.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::if_same_then_else`, `clippy::disallowed_names`, `clippy::eq_op`, `clippy::never_loop`, `clippy::no_effect`, `clippy::unused_unit`, `clippy::zero_divided_by_zero`, `clippy::branches_sharing_code`.
- Rust lint/feature attributes also shape compilation: `dead_code`, `unreachable_code`.
- Imports/modules used by the fixture: `use std::ops::*;`, `mod issue_8836 { fn do_not_lint() { if true { todo!() } else { todo!() } if true { todo!();`, `mod issue_11213 { fn reproducer(x: bool) -> bool { if x { 0_u8.is_power_of_two() } else { 0_u16.is_power_of_two() } } // a more obvious reproducer that shows // why the code above is problematic: fn v2(x: bool) -> bool { trait Helper { fn is_u8(&self) -> bool;`, `mod issue16505 { macro_rules! foo { (< $hi:literal : $lo:literal > | $N:tt bits) => {{ const NEW_N_: usize = $hi - $lo + 1;`.
- Local data types include `Foo`, `Helper`.
- Implementation blocks cover `Helper for u8`, `Helper for u16`.
- Callable entry points and helpers include `foo`, `if_same_then_else`, `func`, `f`, `do_not_lint`, `reproducer`, `v2`, `is_u8`, `do_lint`, `main`.
- Notable macro calls include `unimplemented`, `todo`, `println`, `foo`, `macro_rules`, which are part of the syntactic surface the UI test feeds to Clippy.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Macro definitions or macro calls are part of the flow, so span provenance and expansion hygiene matter.
- Loop bodies provide repeated access patterns that distinguish acceptable iteration from linted forms.
- Conditional branches are used to compare linted and non-linted control-flow shapes.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.
- Direct dependency surface from imports/modules: `std::ops::*`, `mod issue_8836 { fn do_not_lint() { if true { todo!() } else { todo!() } if true { todo!()`, `mod issue_11213 { fn reproducer(x: bool) -> bool { if x { 0_u8.is_power_of_two() } else { 0_u16.is_power_of_two() } } // a more obvious reproducer that shows // why the code above is problematic: fn v2(x: bool) -> bool { trait Helper { fn is_u8(&self) -> bool`, `mod issue16505 { macro_rules! foo { (< $hi:literal : $lo:literal > | $N:tt bits) => {{ const NEW_N_: usize = $hi - $lo + 1`.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (23 marker-bearing lines), making span stability part of the contract.
- Auxiliary crates or modules connect this file to sibling test inputs.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- Macro expansion and hygiene can hide the original span, so diagnostics must avoid suggesting edits in generated or ambiguous code.

## Test/Build Signals
- Source size: 324 lines, 285 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::if_same_then_else`, `clippy::disallowed_names`, `clippy::eq_op`, `clippy::never_loop`, `clippy::no_effect`, `clippy::unused_unit`, `clippy::zero_divided_by_zero`, `clippy::branches_sharing_code`.
- Inline annotations provide 23 local diagnostic expectations for stderr comparison.
