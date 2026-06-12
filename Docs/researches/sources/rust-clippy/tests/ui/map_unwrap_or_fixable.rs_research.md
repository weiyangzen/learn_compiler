# Research: sources/rust-clippy/tests/ui/map_unwrap_or_fixable.rs
## Purpose
This listed Clippy UI source is a focused regression test for rustfix-safe `map(...).unwrap_or(...)` replacements. It is 95 lines long and exercises `map_unwrap_or` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `map_unwrap_or`.
- Top-level functions include `option_methods`, `result_methods`, `main`, `issue15714`, `issue15713`.
- The examples rely on method calls such as `get_mut`, `insert`, `map`, `to_owned`, `unwrap_or`, `unwrap_or_else` and associated calls such as `HashMap::new`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. It deliberately covers loop constructs, branching and pattern matching so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![warn(clippy::map_unwrap_or)]`
Harness directives declared in the file:
- `//@aux-build:option_helpers.rs`
Imports/extern crates used by the examples:
- `extern crate option_helpers;`
- `use std::collections::HashMap;`

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/map_unwrap_or_fixable.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. The harness directives alter that integration by requesting auxiliary crates, rustfix behavior, compile mode, or feature handling as declared above. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- Rustfix output is important; span selection must preserve formatting, comments, and expression precedence.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- Harness directive `//@aux-build:option_helpers.rs`
- Inline `//~` annotations assert 11 expected diagnostic marker(s), primarily for `map_unwrap_or`.
- The filename/content indicates machine-applicable suggestions should be validated by rustfix where the harness enables it.
- Local declaration count: 5 parsed declarations and 11 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
