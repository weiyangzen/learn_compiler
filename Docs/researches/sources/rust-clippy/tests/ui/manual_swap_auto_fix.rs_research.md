# Research: sources/rust-clippy/tests/ui/manual_swap_auto_fix.rs
## Purpose
This listed Clippy UI source is a focused regression test for temporary-variable slice/index swaps that should become `swap` calls. It is 94 lines long and exercises `manual_swap` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `manual_swap`.
- Top-level functions include `swap1`, `swap2`, `swap3`, `swap4`, `swap5`, `swap6`, `swap7`, `swap8`, and 1 more.

## Control Flow
The file is organized as independent functions/modules rather than a runtime scenario; the UI harness compiles it and checks diagnostics statically. It deliberately covers loop constructs so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![warn(clippy::manual_swap)]`
- `#![no_main]`
- The examples rely only on prelude/core language items unless noted by attributes or fully qualified paths.

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/manual_swap_auto_fix.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- Rustfix output is important; span selection must preserve formatting, comments, and expression precedence.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- No explicit compile directive is present, so this follows the default Clippy UI-test compile-and-compare flow.
- Inline `//~` annotations assert 9 expected diagnostic marker(s), primarily for `manual_swap`.
- The filename/content indicates machine-applicable suggestions should be validated by rustfix where the harness enables it.
- Local declaration count: 9 parsed declarations and 9 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
