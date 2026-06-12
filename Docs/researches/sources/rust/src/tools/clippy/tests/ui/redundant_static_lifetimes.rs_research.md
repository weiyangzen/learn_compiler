# Research: sources/rust/src/tools/clippy/tests/ui/redundant_static_lifetimes.rs
## Purpose
- This source is a focused Clippy UI coverage touching `msrv` behavior. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 9 expects `redundant_static_lifetimes` near `const VAR_ONE: &'static str = "Test constant #1"; // ERROR: Consider removing 'static.`; line 14 expects `redundant_static_lifetimes` near `const VAR_THREE: &[&'static str] = &["one", "two"]; // ERROR: Consider removing 'static`; line 17 expects `redundant_static_lifetimes` near `const VAR_FOUR: (&str, (&str, &'static str), &'static str) = ("on", ("th", "th"), "on"); // ERROR: Consider removing 'static`; line 18 expects `redundant_static_lifetimes` near `const VAR_FOUR: (&str, (&str, &'static str), &'static str) = ("on", ("th", "th"), "on"); // ERROR: Consider removing 'static`.

## Important APIs/Data Structures
- Defined functions, types, constants, or macros include `main`, `msrv_1_16`, `msrv_1_17`, `Foo`, `Bar`, `VAR_ONE`, `VAR_TWO`, `VAR_THREE`, `VAR_FOUR`, `VAR_SIX`, `VAR_HEIGHT`, `VAR_SLICE`.
- Important APIs and operations exercised include `FIXME`, `VAR_FOUR:`, `static`, `main`, `msrv_1_16`, `msrv_1_17`.

## Control Flow
- Top-level flow is organized around ``msrv_1_16`, `msrv_1_17`, `Foo`, `Bar`, `VAR_ONE`, `VAR_TWO`` plus `main` or compile-only entry points.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.

## Dependencies
- No out-of-file dependencies are visible beyond the standard prelude and the Clippy UI harness.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- The fixture provides helper definitions consumed by a sibling UI test rather than acting as a standalone lint target.

## Risks
- MSRV-gated suggestions can regress if the minimum-version attributes or stabilization boundaries change.
- Unsafe or low-level operations are present only to expose lint behavior; semantic cleanup can invalidate the test intent.

## Test/Build Signals
- Contains 18 `//~` expectation marker(s) for `redundant_static_lifetimes`.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

