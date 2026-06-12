# Research: sources/rust/src/tools/clippy/tests/ui/collection_is_never_read.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::useless_vec`, `clippy::collection_is_never_read`, `clippy::let_unit_value`, `clippy::self_assignment`, `clippy::ptr_arg`. It contains 257 line(s) and 20 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `main`, `not_a_collection`, `no_access_at_all`, `write_without_read`, `read_without_write`, `write_and_read`, `write_after_read`, `write_before_reassign`, `read_in_closure`, `write_in_closure`, `read_in_format`, `shadowing_1`, `shadowing_2`, `fake_read_1`, `... (16 more)`
- structs: `MyStruct`, `Sender`
- traits: `VecExt`
- impl targets: `MyStruct`, `Vec<T>`, `Sender`
- lint attribute surface: `allow(unused, clippy::useless_vec)`, `warn(clippy::collection_is_never_read)`, `allow(clippy::let_unit_value)`, `allow(clippy::self_assignment)`, `allow(clippy::ptr_arg)`

## Control Flow
- `if`/`else` branching
- `for` iteration
- `let` bindings and local expression probes
- explicit return paths
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- import `std::collections::{HashMap, HashSet}`

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::useless_vec`, `clippy::collection_is_never_read`, `clippy::let_unit_value`, `clippy::self_assignment`, `clippy::ptr_arg`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- crate attribute `#![allow(unused, clippy::useless_vec)]`
- crate attribute `#![warn(clippy::collection_is_never_read)]`
- 20 inline diagnostic expectation anchor(s)

