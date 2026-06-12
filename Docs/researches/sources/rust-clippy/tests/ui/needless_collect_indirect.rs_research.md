# Research: sources/rust-clippy/tests/ui/needless_collect_indirect.rs

## Purpose

`sources/rust-clippy/tests/ui/needless_collect_indirect.rs` is a Rust Clippy UI test for temporary collections that can be avoided. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `needless_collect` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: temporary collections that can be avoided; focus area: iterator collection followed by direct queries or immediate consumption.
- Lint configuration references: `clippy::uninlined_format_args, clippy::useless_vec, clippy::needless_ifs, clippy::iter_next_slice, clippy::iter_count, clippy::needless_collect`.
- Local declarations: fn items: main, lint_vec, lint_vec_deque, lint_linked_list, lint_binary_heap, dont_lint, direct_mapping_with_used_mutable_reference, indirectly_mapping_with_used_mutable_reference, indirect_collect_after_indirect_mapping_with_used_mutable_reference, allow_test and 10 more.
- Embedded intent/regression comments include: `Fix #5991`, `Fix #6297`.

## Control Flow

`main` drives the primary diagnostic matrix; 3 nested module(s) isolate regression or namespace-sensitive cases; for-loops exercise iterator/range behavior; loop constructs exercise break/continue and reachability paths; if/else branches cover positive and negative simplification cases. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real needless collect cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

standard/core imports: use std::collections::{BinaryHeap, HashMap, HashSet, LinkedList, VecDeque}, use super::*, use super::*.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint.

## Risks

diagnostic spans must stay aligned with the `//~` anchors negative examples protect against over-eager linting embedded issue/regression comments indicate historically fragile behavior

## Test and Build Signals

Success signal: compiling this 345-line UI fixture under Clippy emits the expected `needless_collect`-related diagnostics at 16 inline marker(s). Allow attributes (2) suppress neighboring lints so this file remains focused on its target behavior.
