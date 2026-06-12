# Research: sources/rust/src/tools/clippy/tests/ui/branches_sharing_code/shared_at_top.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::branches_sharing_code`, `clippy::if_same_then_else`, `clippy::mixed_read_write_in_expression`, `clippy::uninlined_format_args`, `clippy::vec_init_then_push`. It contains 157 line(s) and 8 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `simple_examples`, `simple_but_suggestion_is_invalid`, `check_if_same_than_else_mask`, `pf_local_with_inferred_type_issue7053`, `main`, `foo`, `share_on_top`
- macros/proc macros: `qux`
- lint attribute surface: `deny(clippy::branches_sharing_code, clippy::if_same_then_else)`, `allow(dead_code)`, `allow(clippy::mixed_read_write_in_expression, clippy::uninlined_format_args)`, `allow(clippy::if_same_then_else)`, `allow(clippy::vec_init_then_push)`

## Control Flow
- `if`/`else` branching
- `let` bindings and local expression probes
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- No explicit imports or external crates are required beyond the compiler prelude/test harness context.

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::branches_sharing_code`, `clippy::if_same_then_else`, `clippy::mixed_read_write_in_expression`, `clippy::uninlined_format_args`, `clippy::vec_init_then_push`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- compiletest directive `@no-rustfix`
- crate attribute `#![deny(clippy::branches_sharing_code, clippy::if_same_then_else)]`
- crate attribute `#![allow(dead_code)]`
- crate attribute `#![allow(clippy::mixed_read_write_in_expression, clippy::uninlined_format_args)]`
- 8 inline diagnostic expectation anchor(s)

