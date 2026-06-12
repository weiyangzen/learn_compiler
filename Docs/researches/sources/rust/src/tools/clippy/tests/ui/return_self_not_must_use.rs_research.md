# Research: sources/rust/src/tools/clippy/tests/ui/return_self_not_must_use.rs
## Purpose
- This source is a focused Clippy UI coverage for `return_self_not_must_use`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 9 expects `return_self_not_must_use` near `fn what(&self) -> Self;`; line 21 expects `return_self_not_must_use` near `pub fn foo(&self) -> Self {`; line 26 expects `return_self_not_must_use` near `pub fn bar(self) -> Self {`.

## Important APIs/Data Structures
- Primary lint surface: `return_self_not_must_use`.
- Defined functions, types, constants, or macros include `what`, `what2`, `not_new`, `foo`, `bar`, `foo2`, `foo3`, `foo4`, `Bar`, `Foo`, `Whatever`.
- Important APIs and operations exercised include `what`, `here!`, `what2`, `not_new`, `foo`, `bar`, `foo2`, `foo3`, `foo4`, `self.foo2`.

## Control Flow
- Top-level flow is organized around ``what`, `what2`, `not_new`, `foo`, `bar`, `foo2`` plus `main` or compile-only entry points.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.

## Dependencies
- No out-of-file dependencies are visible beyond the standard prelude and the Clippy UI harness.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- The fixture is self-contained apart from the standard prelude and Clippy lint driver.

## Risks
- The main risk is over-normalizing the fixture and removing positive or negative examples that pin a specific Clippy diagnostic boundary.
- Expected behavior is tied to ``return_self_not_must_use``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 3 `//~` expectation marker(s) for `return_self_not_must_use`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

