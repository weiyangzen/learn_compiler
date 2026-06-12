# Research: sources/rust-clippy/tests/ui/mixed_attributes_style/mod_declaration.rs
## Purpose
This listed Clippy UI source is a focused regression test for module declaration behavior for mixed attribute style tests. It is 5 lines long and exercises `mod_declaration` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `mod_declaration`.
- Top-level functions include top-level examples.
- Modules: `submodule`.

## Control Flow
The file is organized as independent functions/modules rather than a runtime scenario; the UI harness compiles it and checks diagnostics statically. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
- No crate-level attributes are declared in the listed file.
Harness directives declared in the file:
- `//@error-in-other-file: item has both inner and outer attributes`
- The examples rely only on prelude/core language items unless noted by attributes or fully qualified paths.

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/mixed_attributes_style/mod_declaration.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. The harness directives alter that integration by requesting auxiliary crates, rustfix behavior, compile mode, or feature handling as declared above. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- The main risk is over-broad lint matching: negative examples in the same file document cases that must stay silent.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- Harness directive `//@error-in-other-file: item has both inner and outer attributes`
- There are no inline diagnostic markers; the file is likely a check-pass or regression guard for absence of the lint.
- Local declaration count: 1 parsed declarations and 0 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
