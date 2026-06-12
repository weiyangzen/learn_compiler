# Research: sources/rust/src/tools/clippy/tests/ui/branches_sharing_code/shared_at_bottom.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::if_same_then_else`, `clippy::branches_sharing_code`, `clippy::equatable_if_let`, `clippy::uninlined_format_args`, `clippy::redundant_pattern_matching`. It contains 364 line(s) and 16 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `simple_examples`, `simple_but_suggestion_is_invalid`, `not_moveable_due_to_value_scope`, `added_note_for_expression_use`, `test_suggestion_with_weird_formatting`, `fp_test`, `fp_if_let_issue7054`, `main`, `foo`, `share_on_bottom`, `issue15004`, `issue15347`
- type aliases: `ISize`
- constants/statics: `A`, `B`, `C`
- macros/proc macros: `qux`
- lint attribute surface: `deny(clippy::if_same_then_else, clippy::branches_sharing_code)`, `allow(clippy::equatable_if_let, clippy::uninlined_format_args, clippy::redundant_pattern_matching, dead_code)`

## Control Flow
- `if`/`else` branching
- `for` iteration
- `if let` pattern checks
- `let` bindings and local expression probes
- explicit return paths
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- import `std::num::NonZeroIsize`

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::if_same_then_else`, `clippy::branches_sharing_code`, `clippy::equatable_if_let`, `clippy::uninlined_format_args`, `clippy::redundant_pattern_matching`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- compiletest directive `@no-rustfix`
- crate attribute `#![deny(clippy::if_same_then_else, clippy::branches_sharing_code)]`
- crate attribute `#![allow(
    clippy::equatable_if_let,
    clippy::uninlined_format_args,
    clippy::redundant_pattern_matching,
    dead_code
)]`
- 16 inline diagnostic expectation anchor(s)

