# Research: sources/rust-clippy/tests/ui/manual_unwrap_or_default.rs
## Purpose
This listed Clippy UI source is a focused regression test for manual defaulting patterns equivalent to `unwrap_or_default`. It is 185 lines long and exercises `manual_unwrap_or_default` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `manual_unwrap_or_default`.
- Top-level functions include `main`, `no_deref_ptr`, `issue_12568`, `issue_12569`, `issue_12928`, `allowed_manual_unwrap_or_zero`, `bar`, `issue_15807`.
- Structs: `X`, `Y`, `Foo`.
- Modules: `issue14716`.
- The examples rely on method calls such as `checked_div`, `get` and associated calls such as `String::new`, `Vec::default`, `std::collections::HashMap::from`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. It deliberately covers branching and pattern matching, unsafe blocks or unsafe functions, const contexts so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![warn(clippy::manual_unwrap_or_default)]`
- `#![allow(clippy::unnecessary_literal_unwrap)]`
- The examples rely only on prelude/core language items unless noted by attributes or fully qualified paths.

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/manual_unwrap_or_default.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- Unsafe-code examples make type preservation and diagnostic span precision especially important.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- No explicit compile directive is present, so this follows the default Clippy UI-test compile-and-compare flow.
- Inline `//~` annotations assert 11 expected diagnostic marker(s), primarily for `manual_unwrap_or_default`.
- Local declaration count: 12 parsed declarations and 11 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
