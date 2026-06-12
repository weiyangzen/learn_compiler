# Research: sources/rust/src/tools/clippy/tests/ui/box_collection.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::boxed_local`, `clippy::needless_pass_by_value`, `clippy::disallowed_names`. It contains 64 line(s) and 9 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `test_macro`, `test1`, `test2`, `test3`, `test4`, `test5`, `test6`, `test7`, `test8`, `test9`, `test10`, `test_local_not_linted`, `pub_test`, `pub_test_ret`, `... (1 more)`
- macros/proc macros: `boxit`
- lint attribute surface: `allow(clippy::boxed_local, clippy::needless_pass_by_value, clippy::disallowed_names, unused)`

## Control Flow
- `if`/`else` branching
- `let` bindings and local expression probes
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- import `std::collections::{BTreeMap, BTreeSet, BinaryHeap, HashMap, HashSet, LinkedList, VecDeque}`

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::boxed_local`, `clippy::needless_pass_by_value`, `clippy::disallowed_names`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- crate attribute `#![allow(
    clippy::boxed_local,
    clippy::needless_pass_by_value,
    clippy::disallowed_names,
    unused
)]`
- 9 inline diagnostic expectation anchor(s)

