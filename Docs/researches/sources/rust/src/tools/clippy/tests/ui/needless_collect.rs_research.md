# Research: sources/rust/src/tools/clippy/tests/ui/needless_collect.rs

## Purpose

This is a Clippy UI test for `needless_collect` (materializing an iterator collection immediately before using a query or passing it to an iterator-taking API). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 26 expected diagnostic annotations marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `needless_collect`. Functions and methods exercised: `main`, `deref`, `into_iter`, `from_iter`, `foo`, `bar`, `baz`, `captures_ref_mut`, `new`, `get`, `captures_phantom`, `issue8055`, `next`, `issue16270`, `vec_push`, `vec_push_no_iter`, plus 7 more. Local data types and modules: structs `VecWrapper`, `MyRef`, `Foo`; enums none; traits none; modules `issue9191`, `issue8055_regression`, `collect_push_then_iter`. Notable method or associated-call surface: `collect`, `iter`, `into_iter`, `map`, `len`, `is_empty`, `contains`, `push`, `cloned`, `push_front`, `push_back`, `extend`, `clone`, `as_slice`. Macros appearing in the fixture include `vec`, `todo`.

## Control Flow

`main` drives the scenarios. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include `if`, `for`, `return`, and the test relies on compiletest comparing 26 annotated diagnostic sites with Clippy output.

## Dependencies

Imports and extern crates: `use std::collections::{BTreeMap, BTreeSet, BinaryHeap, HashMap, HashSet, LinkedList}`, `use std::cell::Cell`, `use std::collections::HashSet`, `use std::hash::Hash`, `use std::marker::PhantomData`, `use std::ops::Deref`, `use std::collections::{BinaryHeap, LinkedList, VecDeque}`. Compiletest directives: none. Crate-level attributes configure `allow( unused, clippy::needless_ifs, clippy::suspicious_map, clippy::iter_count, clippy::manual_contains )`.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `needless_collect` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is not required; rustfix policy is implicit/default for the test suite.

## Risks

For `needless_collect`, macro expansion and source-span ownership can change whether Clippy should lint or suggest edits; unsafe or ABI-sensitive snippets make semantic preservation more important than style simplification. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 26 `//~` annotations, and unchanged stderr/fixed-output expectations. The file has a `main` entry point; directive coverage is absent. Annotation-like diagnostic comments counted: 26.
