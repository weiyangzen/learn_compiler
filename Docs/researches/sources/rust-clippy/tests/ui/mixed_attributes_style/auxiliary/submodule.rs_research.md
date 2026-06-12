# Research: sources/rust-clippy/tests/ui/mixed_attributes_style/auxiliary/submodule.rs
## Purpose
This listed Clippy UI source is a focused regression test for auxiliary submodule for mixed attribute style tests. It is 8 lines long and exercises `submodule` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `submodule`.
- Top-level functions include top-level examples.
- Modules: `foo`.

## Control Flow
The file is organized as independent functions/modules rather than a runtime scenario; the UI harness compiles it and checks diagnostics statically. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![allow(dead_code)]`
- The examples rely only on prelude/core language items unless noted by attributes or fully qualified paths.

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/mixed_attributes_style/auxiliary/submodule.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- The main risk is over-broad lint matching: negative examples in the same file document cases that must stay silent.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- No explicit compile directive is present, so this follows the default Clippy UI-test compile-and-compare flow.
- There are no inline diagnostic markers; the file is likely a check-pass or regression guard for absence of the lint.
- Local declaration count: 1 parsed declarations and 0 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
