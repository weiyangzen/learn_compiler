# Research: sources/rust-clippy/tests/ui/mixed_attributes_style.rs
## Purpose
This listed Clippy UI source is a focused regression test for mixed inner/outer doc attribute style. It is 101 lines long and exercises `mixed_attributes_style` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `mixed_attributes_style`.
- Top-level functions include `foo1`, `foo2`, `foo3`, `foo4`, `foo5`, `foo6`, `main`, `use_dummy`.
- Modules: `bar`, `tests`, `baz`, `quz`, `issue_12530`, `inner_mod`, `another_mod`, `nested_mod`, and 1 more.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. It deliberately covers const contexts so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![feature(custom_inner_attributes)]`
- `#![warn(clippy::mixed_attributes_style)]`
- `#![allow(clippy::duplicated_attributes)]`
Harness directives declared in the file:
- `//@aux-build:proc_macro_attr.rs`
- `//@compile-flags: --test --cfg dummy_cfg`
Imports/extern crates used by the examples:
- `extern crate proc_macro_attr;`

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/mixed_attributes_style.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. The harness directives alter that integration by requesting auxiliary crates, rustfix behavior, compile mode, or feature handling as declared above. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- Macro expansion hygiene matters; false positives or malformed suggestions from expanded spans would regress this test.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- Harness directive `//@aux-build:proc_macro_attr.rs`
- Harness directive `//@compile-flags: --test --cfg dummy_cfg`
- Inline `//~` annotations assert 7 expected diagnostic marker(s), primarily for `mixed_attributes_style`.
- Local declaration count: 17 parsed declarations and 7 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
