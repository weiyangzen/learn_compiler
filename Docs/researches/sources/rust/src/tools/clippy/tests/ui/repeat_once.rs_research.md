# Research: sources/rust/src/tools/clippy/tests/ui/repeat_once.rs
## Purpose
- This source is a focused Clippy UI coverage for `repeat_once`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 10 expects `repeat_once` near `let a = [1; 5].repeat(1);`; line 12 expects `repeat_once` near `let b = slice.repeat(1);`; line 15 expects `repeat_once` near `let d = "hi".repeat(1);`; line 17 expects `repeat_once` near `let e = s.repeat(1);`.

## Important APIs/Data Structures
- Primary lint surface: `repeat_once`.
- Suppressed helper lints: `redundant_clone`.
- Defined functions, types, constants, or macros include `main`, `N`.
- Important APIs and operations exercised include `main`, `to_string`, `repeat`, `slice.repeat`, `s.repeat`, `string.repeat`.

## Control Flow
- Top-level flow is organized around ``N`` plus `main` or compile-only entry points.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.

## Dependencies
- No out-of-file dependencies are visible beyond the standard prelude and the Clippy UI harness.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- The fixture is self-contained apart from the standard prelude and Clippy lint driver.

## Risks
- The main risk is over-normalizing the fixture and removing positive or negative examples that pin a specific Clippy diagnostic boundary.
- Expected behavior is tied to ``repeat_once``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 5 `//~` expectation marker(s) for `repeat_once`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

