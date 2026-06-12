# Research: sources/rust/src/tools/clippy/tests/ui/branches_sharing_code/shared_at_top_and_bottom.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::branches_sharing_code`, `clippy::if_same_then_else`. It contains 168 line(s) and 6 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `overlapping_eq_regions`, `complexer_example`, `gen_id`, `process_data`, `added_note_for_expression_use`, `main`, `foo`, `share_on_top_and_bottom`
- structs: `DataPack`
- macros/proc macros: `qux`
- lint attribute surface: `deny(clippy::branches_sharing_code, clippy::if_same_then_else)`, `allow(dead_code)`

## Control Flow
- `if`/`else` branching
- `let` bindings and local expression probes
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- No explicit imports or external crates are required beyond the compiler prelude/test harness context.

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::branches_sharing_code`, `clippy::if_same_then_else`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- compiletest directive `@no-rustfix`
- crate attribute `#![deny(clippy::branches_sharing_code, clippy::if_same_then_else)]`
- crate attribute `#![allow(dead_code)]`
- 6 inline diagnostic expectation anchor(s)

