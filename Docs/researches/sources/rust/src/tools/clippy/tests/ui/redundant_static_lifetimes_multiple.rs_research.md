# Research: sources/rust/src/tools/clippy/tests/ui/redundant_static_lifetimes_multiple.rs
## Purpose
- This source is a focused Rust/Clippy UI fixture behavior for `redundant_static_lifetimes_multiple`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 5 expects `redundant_static_lifetimes` near `const VAR_FIVE: &'static [&[&'static str]] = &[&["test"], &["other one"]]; // ERROR: Consider removing 'static`; line 6 expects `redundant_static_lifetimes` near `const VAR_FIVE: &'static [&[&'static str]] = &[&["test"], &["other one"]]; // ERROR: Consider removing 'static`; line 9 expects `redundant_static_lifetimes` near `const VAR_SEVEN: &[&(&str, &'static [&'static str])] = &[&("one", &["other one"])];`; line 10 expects `redundant_static_lifetimes` near `const VAR_SEVEN: &[&(&str, &'static [&'static str])] = &[&("one", &["other one"])];`.

## Important APIs/Data Structures
- Defined functions, types, constants, or macros include `main`, `VAR_FIVE`, `VAR_SEVEN`, `STATIC_VAR_FOUR`, `STATIC_VAR_FIVE`, `STATIC_VAR_SEVEN`.
- Important APIs and operations exercised include `STATIC_VAR_FOUR:`, `main`.

## Control Flow
- Top-level flow is organized around ``VAR_FIVE`, `VAR_SEVEN`, `STATIC_VAR_FOUR`, `STATIC_VAR_FIVE`, `STATIC_VAR_SEVEN`` plus `main` or compile-only entry points.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.
- The UI harness is told not to apply rustfix because suggestions are intentionally overlapping, ambiguous, or otherwise unfixable.

## Dependencies
- Compiletest directives: `//@no-rustfix: overlapping suggestions`.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- The fixture provides helper definitions consumed by a sibling UI test rather than acting as a standalone lint target.

## Risks
- Rustfix output is deliberately disabled, so changing suggestion applicability may require updating test directives and stderr expectations.

## Test/Build Signals
- Contains 10 `//~` expectation marker(s) for `redundant_static_lifetimes`.
- UI directives present: `//@no-rustfix: overlapping suggestions`.
- Rustfix is explicitly disabled for this fixture.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

