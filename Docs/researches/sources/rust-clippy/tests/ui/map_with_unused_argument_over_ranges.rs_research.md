# Research: sources/rust-clippy/tests/ui/map_with_unused_argument_over_ranges.rs
## Purpose
This listed Clippy UI source is a focused regression test for range iterator `map` closures with unused arguments. It is 105 lines long and exercises `map_with_unused_argument_over_ranges` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `map_with_unused_argument_over_ranges`.
- Top-level functions include `do_something`, `do_something_interesting`, `main`, `msrv_1_27`, `msrv_1_28`, `msrv_1_82`, `wrongly_unmangled_macros`.
- Local macros include `r`, `test`, usually to check macro hygiene and suggestion applicability.
- The examples rely on method calls such as `chars`, `map`, `upper_fn`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. It deliberately covers macro-expanded examples so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![warn(clippy::map_with_unused_argument_over_ranges)]`
- The examples rely only on prelude/core language items unless noted by attributes or fully qualified paths.
- MSRV attributes present: `1.27`, `1.28`, `1.81`.

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/map_with_unused_argument_over_ranges.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. Macro usage also connects this test to Clippy's expansion-aware span filtering. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- Macro expansion hygiene matters; false positives or malformed suggestions from expanded spans would regress this test.
- MSRV gates are explicitly tested, so changing stabilization thresholds can flip expected diagnostics.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- No explicit compile directive is present, so this follows the default Clippy UI-test compile-and-compare flow.
- Inline `//~` annotations assert 20 expected diagnostic marker(s), primarily for `map_with_unused_argument_over_ranges`.
- Local declaration count: 9 parsed declarations and 20 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
