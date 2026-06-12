# Research: sources/rust/src/tools/clippy/tests/ui/cast.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::cast_precision_loss`, `clippy::cast_possible_truncation`, `clippy::cast_sign_loss`, `clippy::cast_possible_wrap`, `clippy::cast_abs_to_unsigned`, `... (5 more)`. It contains 594 line(s) and 95 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `main`, `test`, `avoid_subtract_overflow`, `issue11426`, `issue11642`, `square`, `foo`, `issue11738`, `issue12506`, `issue12721`, `x`, `msrv_supports_cast_signed`, `msrv_doesnt_supports_cast_signed`, `issue16045`, `... (1 more)`
- enums: `E1`, `E2`, `E3`, `E4`, `E5`, `E6`, `E7`, `E8`, `... (2 more)`
- impl targets: `E1`, `E2`, `E3`, `E4`, `E5`, `E6`, `E7`, `E8`, `... (2 more)`
- macros/proc macros: `m`
- lint attribute surface: `warn(clippy::cast_precision_loss, clippy::cast_possible_truncation, clippy::cast_sign_loss, clippy::cast_possible_wrap)`, `allow(clippy::cast_abs_to_unsigned, clippy::no_effect, clippy::unnecessary_min_or_max, clippy::unnecessary_operation)`

## Control Flow
- `for` iteration
- `let` bindings and local expression probes
- `unsafe` blocks or raw operations
- explicit return paths
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- No explicit imports or external crates are required beyond the compiler prelude/test harness context.

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::cast_precision_loss`, `clippy::cast_possible_truncation`, `clippy::cast_sign_loss`, `clippy::cast_possible_wrap`, `clippy::cast_abs_to_unsigned`, `clippy::no_effect`, `... (4 more)`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.
- Raw pointers/unsafe expressions are intentional probes; simplifying them can remove the lint trigger or crash reproducer.

## Test/Build Signals
- compiletest directive `@no-rustfix: only some diagnostics have suggestions`
- crate attribute `#![warn(
    clippy::cast_precision_loss,
    clippy::cast_possible_truncation,
    clippy::cast_sign_loss,
    clippy::cast_possible_wrap
)]`
- crate attribute `#![allow(
    clippy::cast_abs_to_unsigned,
    clippy::no_effect,
    clippy::unnecessary_min_or_max,
    clippy::unnecessary_operation,
    clippy::unnecessary_literal_unwrap,
    clippy::identity_op
)]`
- 95 inline diagnostic expectation anchor(s)

