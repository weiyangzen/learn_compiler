# Research: sources/rust/src/tools/clippy/tests/ui/ref_patterns.rs
## Purpose
- This source is a focused Clippy UI coverage for `ref_patterns`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 9 expects `ref_patterns` near `Some(ref opt) => {},`; line 16 expects `ref_patterns` near `let ref y = x;`; line 20 expects `ref_patterns` near `fn use_in_parameter(ref x: i32) {}`.

## Important APIs/Data Structures
- Primary lint surface: `ref_patterns`.
- Defined functions, types, constants, or macros include `use_in_pattern`, `use_in_binding`, `use_in_parameter`, `main`.
- Important APIs and operations exercised include `use_in_pattern`, `use_in_binding`, `use_in_parameter`, `main`.

## Control Flow
- Top-level flow is organized around ``use_in_pattern`, `use_in_binding`, `use_in_parameter`` plus `main` or compile-only entry points.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.

## Dependencies
- No out-of-file dependencies are visible beyond the standard prelude and the Clippy UI harness.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- The fixture is self-contained apart from the standard prelude and Clippy lint driver.

## Risks
- The main risk is over-normalizing the fixture and removing positive or negative examples that pin a specific Clippy diagnostic boundary.
- Expected behavior is tied to ``ref_patterns``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 3 `//~` expectation marker(s) for `ref_patterns`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

