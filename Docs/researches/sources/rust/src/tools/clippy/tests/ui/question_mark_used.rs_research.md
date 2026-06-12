# Research: sources/rust/src/tools/clippy/tests/ui/question_mark_used.rs
## Purpose
- This source is a focused Clippy UI coverage for `question_mark_used`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 12 expects `question_mark_used` near `other_function()?;`.

## Important APIs/Data Structures
- Primary lint surface: `question_mark_used`.
- Defined functions, types, constants, or macros include `other_function`, `my_function`, `main`.
- Important APIs and operations exercised include `other_function`, `my_function`, `main`.

## Control Flow
- Uses Option/Result/Poll-style control flow with branches, matches, and early returns to validate simplification lints without changing semantics.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.

## Dependencies
- No out-of-file dependencies are visible beyond the standard prelude and the Clippy UI harness.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- The fixture is self-contained apart from the standard prelude and Clippy lint driver.

## Risks
- The main risk is over-normalizing the fixture and removing positive or negative examples that pin a specific Clippy diagnostic boundary.
- Expected behavior is tied to ``question_mark_used``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 1 `//~` expectation marker(s) for `question_mark_used`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

