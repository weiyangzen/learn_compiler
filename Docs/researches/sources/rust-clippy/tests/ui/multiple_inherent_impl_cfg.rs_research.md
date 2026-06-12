# Research: sources/rust-clippy/tests/ui/multiple_inherent_impl_cfg.rs
## Purpose
This listed Clippy UI source is a focused regression test for multiple inherent impl blocks with cfg attributes. It is 44 lines long and exercises `multiple_inherent_impl` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `multiple_inherent_impl`.
- Top-level functions include `main`.
- Structs: `A`, `B`, `C`.
- Impl blocks cover `A`, `B`, `C`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![deny(clippy::multiple_inherent_impl)]`
Harness directives declared in the file:
- `//@compile-flags: --cfg test`
- The examples rely only on prelude/core language items unless noted by attributes or fully qualified paths.

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/multiple_inherent_impl_cfg.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. The harness directives alter that integration by requesting auxiliary crates, rustfix behavior, compile mode, or feature handling as declared above. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- The main risk is over-broad lint matching: negative examples in the same file document cases that must stay silent.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- Harness directive `//@compile-flags: --cfg test`
- Inline `//~` annotations assert 5 expected diagnostic marker(s), primarily for `multiple_inherent_impl`.
- Local declaration count: 7 parsed declarations and 5 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
