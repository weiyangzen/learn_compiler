# Research: sources/rust/src/tools/clippy/tests/ui/implicit_hasher.rs

## Purpose
This Clippy UI test fixture exercises public hash-based types that expose implicit hasher choices. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. Source comments/directives highlight cases such as: OK, don't suggest to modify these; When the macro is in a different file, the suggestion spans can't be combined properly; and should not cause an ICE.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::implicit_hasher`.
- Imports/modules used by the fixture: `extern crate proc_macros;`, `use std::cmp::Eq;`, `use std::collections::{HashMap, HashSet};`, `use std::hash::{BuildHasher, Hash};`, `use super::*;`, `mod issue16128 { use super::*;`.
- Local data types include `Foo`.
- Implementation blocks cover `Foo<i8> for HashMap<K, V>`, `Foo<i8> for (HashMap<K, V>,)`, `Foo<i16> for HashMap<String, String>`, `Foo<i32> for HashMap<K, V, S>`, `Foo<i64> for HashMap<String, String, S>`, `Foo<i8> for HashSet<T>`, `Foo<i16> for HashSet<String>`, `Foo<i32> for HashSet<T, S>`, `Foo<i64> for HashSet<String, S>`, `Foo<u8> for HashMap<K, V>`.
- Callable entry points and helpers include `make`, `map`, `set`, `bar`, `f`, `election_vote`, `main`.
- Notable macro calls include `times_ten`, `inline`, `__implicit_hasher_test_macro`, `external`, `macro_rules`, which are part of the syntactic surface the UI test feeds to Clippy.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Async blocks/functions are compiled to expose future-capture behavior to the lint.
- Macro definitions or macro calls are part of the flow, so span provenance and expansion hygiene matter.
- Loop bodies provide repeated access patterns that distinguish acceptable iteration from linted forms.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.
- Direct dependency surface from imports/modules: `extern crate proc_macros`, `std::cmp::Eq`, `std::collections::{HashMap, HashSet}`, `std::hash::{BuildHasher, Hash}`, `super::*`, `mod issue16128 { super::*`.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (11 marker-bearing lines), making span stability part of the contract.
- Auxiliary crates or modules connect this file to sibling test inputs.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- Macro expansion and hygiene can hide the original span, so diagnostics must avoid suggesting edits in generated or ambiguous code.
- Collection iteration examples must distinguish deterministic APIs from hash-order-sensitive behavior.
- Future-size or Send diagnostics can depend on capture layout and compiler lowering details.

## Test/Build Signals
- Source size: 135 lines, 115 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::implicit_hasher`.
- Inline annotations provide 11 local diagnostic expectations for stderr comparison.
