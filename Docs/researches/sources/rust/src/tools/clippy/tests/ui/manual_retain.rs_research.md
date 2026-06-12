# Research: sources/rust/src/tools/clippy/tests/ui/manual_retain.rs

## Purpose
This fixture tests Clippy recognition of `manual_retain` patterns: hand-written control flow, arithmetic, iterator, option/result, or collection code that should map to a clearer standard-library API, plus boundary cases where no suggestion should be emitted.

## Important APIs/Data Structures
Primary lint surface: `clippy::manual_retain`, `clippy::needless_borrowed_reference`, `clippy::redundant_clone`. Functions include `main`, `binary_heap_retain`, `btree_map_retain`, `btree_set_retain`, `hash_map_retain`, `hash_set_retain`, `string_retain`, `vec_retain`, plus 8 more. Types include structs none, enums none, and traits none. Macros defined here: none.

## Control Flow
`main` is the primary execution container for most lint trigger expressions. The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
imports `std::collections::{BTreeMap, BTreeSet, BinaryHeap, HashMap, HashSet, VecDeque}`. contains MSRV-gated expectations or version-named test functions.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
MSRV-specific cases encode version-sensitive lint enablement.

## Test/Build Signals
340 source lines; lint attributes mention `clippy::manual_retain`, `clippy::needless_borrowed_reference`, `clippy::redundant_clone`; no special compiletest directive beyond inline lint attributes.
