# Research: sources/rust/src/tools/clippy/tests/ui/repeat_vec_with_capacity.rs
## Purpose
- This source is a focused Clippy UI coverage for `repeat_vec_with_capacity`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 7 expects `repeat_vec_with_capacity` near `vec![Vec::<()>::with_capacity(42); 123];`; line 13 expects `repeat_vec_with_capacity` near `vec![Vec::<()>::with_capacity(42); n];`; line 28 expects `repeat_vec_with_capacity` near `std::iter::repeat(Vec::<()>::with_capacity(42));`.

## Important APIs/Data Structures
- Primary lint surface: `repeat_vec_with_capacity`.
- Suppressed helper lints: `map_with_unused_argument_over_ranges`.
- Defined functions, types, constants, or macros include `main`, `msrv_check`, `from_macro`.
- Important APIs and operations exercised include `main`, `with_capacity`, `from_macro!`, `std::iter::repeat`, `msrv_check`.

## Control Flow
- Top-level flow is organized around ``msrv_check`, `from_macro`` plus `main` or compile-only entry points.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.

## Dependencies
- No out-of-file dependencies are visible beyond the standard prelude and the Clippy UI harness.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- The fixture is self-contained apart from the standard prelude and Clippy lint driver.

## Risks
- MSRV-gated suggestions can regress if the minimum-version attributes or stabilization boundaries change.
- Macro expansion spans are part of the fixture; moving code across expansion boundaries may create or suppress diagnostics.
- Expected behavior is tied to ``repeat_vec_with_capacity``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 3 `//~` expectation marker(s) for `repeat_vec_with_capacity`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

