# Research: sources/rust/src/tools/clippy/tests/ui/rest_pat_in_fully_bound_structs.rs
## Purpose
- This source is a focused Clippy UI coverage for `rest_pat_in_fully_bound_structs`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 24 expects `rest_pat_in_fully_bound_structs` near `A { a: 5, b: 42, c: "", .. } => {}, // Lint`; line 26 expects `rest_pat_in_fully_bound_structs` near `A { a: 0, b: 0, c: "", .. } => {}, // Lint`; line 33 expects `rest_pat_in_fully_bound_structs` near `A { a: 0, b: 0, c: "", .. } => {}, // Lint`.

## Important APIs/Data Structures
- Primary lint surface: `rest_pat_in_fully_bound_structs`.
- Suppressed helper lints: `struct_field_names`.
- Defined functions, types, constants, or macros include `main`, `A`, `B`, `foo`.
- Important APIs and operations exercised include `main`, `foo!`.

## Control Flow
- Top-level flow is organized around ``A`, `B`, `foo`` plus `main` or compile-only entry points.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.

## Dependencies
- No out-of-file dependencies are visible beyond the standard prelude and the Clippy UI harness.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- The fixture is self-contained apart from the standard prelude and Clippy lint driver.

## Risks
- Macro expansion spans are part of the fixture; moving code across expansion boundaries may create or suppress diagnostics.
- Expected behavior is tied to ``rest_pat_in_fully_bound_structs``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 3 `//~` expectation marker(s) for `rest_pat_in_fully_bound_structs`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

