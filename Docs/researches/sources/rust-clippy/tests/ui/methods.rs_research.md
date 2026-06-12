# Research: sources/rust-clippy/tests/ui/methods.rs
## Purpose
This listed Clippy UI source is a focused regression test for miscellaneous method-oriented Clippy lint coverage. It is 157 lines long and exercises `new_ret_no_self`, `filter_next` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `new_ret_no_self`, `filter_next`.
- Top-level functions include `new`, `to_something`, `mul`, `filter_next`, `filter_next_back`, `main`.
- Structs: `Lt`, `Lt2`, `Lt3`, `U`, `V`, `AsyncNew`, `BadNew`, `T`.
- Impl blocks cover `Lt<'a>`, `Lt2<'a>`, `Lt3<'a>`, `U`, `V<T>`, `AsyncNew`, `BadNew`, `Mul<T> for T`.
- The examples rely on method calls such as `filter`, `iter`, `next`, `next_back`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. It deliberately covers loop constructs so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
- No crate-level attributes are declared in the listed file.
Harness directives declared in the file:
- `//@aux-build:option_helpers.rs`
Imports/extern crates used by the examples:
- `extern crate option_helpers;`
- `use std::collections::{BTreeMap, HashMap, HashSet, VecDeque};`
- `use std::ops::Mul;`
- `use std::rc::{self, Rc};`
- `use std::sync::{self, Arc};`
- `use option_helpers::{IteratorFalsePositives, IteratorMethodFalsePositives};`

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/methods.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. The harness directives alter that integration by requesting auxiliary crates, rustfix behavior, compile mode, or feature handling as declared above. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- The main risk is over-broad lint matching: negative examples in the same file document cases that must stay silent.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- Harness directive `//@aux-build:option_helpers.rs`
- Inline `//~` annotations assert 3 expected diagnostic marker(s), primarily for `new_ret_no_self`, `filter_next`.
- Local declaration count: 22 parsed declarations and 3 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
