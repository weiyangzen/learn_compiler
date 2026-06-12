# Research: sources/rust-clippy/tests/ui/missing_transmute_annotations_unfixable.rs
## Purpose
This listed Clippy UI source is a focused regression test for unfixable `transmute` annotation cases. It is 29 lines long and exercises `missing_transmute_annotations` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `missing_transmute_annotations`.
- Top-level functions include `issue14984`, `e`, `x`, `y`, `a`.
- The examples rely on associated calls such as `std::mem::transmute`, `std::ptr::read`.

## Control Flow
The file is organized as independent functions/modules rather than a runtime scenario; the UI harness compiles it and checks diagnostics statically. It deliberately covers unsafe blocks or unsafe functions so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
- No crate-level attributes are declared in the listed file.
Harness directives declared in the file:
- `//@no-rustfix`
- The examples rely only on prelude/core language items unless noted by attributes or fully qualified paths.

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/missing_transmute_annotations_unfixable.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. The harness directives alter that integration by requesting auxiliary crates, rustfix behavior, compile mode, or feature handling as declared above. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- Suggestion applicability is part of the test surface; some diagnostics are intentionally not rustfix-applied.
- Rustfix output is important; span selection must preserve formatting, comments, and expression precedence.
- Unsafe-code examples make type preservation and diagnostic span precision especially important.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- Harness directive `//@no-rustfix`
- Inline `//~` annotations assert 4 expected diagnostic marker(s), primarily for `missing_transmute_annotations`.
- The filename/content indicates machine-applicable suggestions should be validated by rustfix where the harness enables it.
- Local declaration count: 5 parsed declarations and 4 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
