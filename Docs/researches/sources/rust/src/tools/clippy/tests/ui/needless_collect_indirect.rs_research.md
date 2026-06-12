# Research: sources/rust/src/tools/clippy/tests/ui/needless_collect_indirect.rs

## Purpose

This is a Clippy UI test for `needless_collect` (materializing an iterator collection immediately before using a query or passing it to an iterator-taking API). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 16 expected diagnostic annotations marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `needless_collect`. Functions and methods exercised: `main`, `lint_vec`, `lint_vec_deque`, `lint_linked_list`, `lint_binary_heap`, `dont_lint`, `direct_mapping_with_used_mutable_reference`, `indirectly_mapping_with_used_mutable_reference`, `indirect_collect_after_indirect_mapping_with_used_mutable_reference`, `allow_test`, `test_for`, `test_while`, `test_loop`, `test_while_let`, `test_if_cond`, `test_if_cond_false_case`, plus 4 more. Local data types and modules: structs none; enums none; traits none; modules `issue7110`, `issue7975`, `issue_8553`. Notable method or associated-call surface: `collect`, `iter`, `map`, `len`, `contains`, `into_iter`, `push`, `to_string`, `is_empty`, `filter`, `split`, `clone`, `any`. Macros appearing in the fixture include `vec`, `println`, `todo`.

## Control Flow

`main` drives the scenarios. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include `if`, `else`, `for`, `while`, `loop`, `break`, and the test relies on compiletest comparing 16 annotated diagnostic sites with Clippy output.

## Dependencies

Imports and extern crates: `use std::collections::{BinaryHeap, HashMap, HashSet, LinkedList, VecDeque}`, `use super::*`, `use super::*`. Compiletest directives: none. Crate-level attributes configure `allow( clippy::uninlined_format_args, clippy::useless_vec, clippy::needless_ifs, clippy::iter_next_slice, clippy::iter_c`, `warn(clippy::needless_collect)`.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `needless_collect` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is not required; rustfix policy is implicit/default for the test suite.

## Risks

For `needless_collect`, macro expansion and source-span ownership can change whether Clippy should lint or suggest edits. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 16 `//~` annotations, and unchanged stderr/fixed-output expectations. The file has a `main` entry point; directive coverage is absent. Annotation-like diagnostic comments counted: 16.
