# Research: sources/rust/src/tools/clippy/tests/ui/redundant_pub_crate.rs
## Purpose
- This source is a focused Clippy UI coverage for `redundant_pub_crate`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 9 expects `redundant_pub_crate` near `pub(crate) fn g() {} // private due to m1`; line 16 expects `redundant_pub_crate` near `pub(crate) fn g() {} // private due to m1_1 and m1`; line 21 expects `redundant_pub_crate` near `pub(crate) mod m1_2 {`; line 26 expects `redundant_pub_crate` near `pub(crate) fn g() {} // private due to m1_2 and m1`.

## Important APIs/Data Structures
- Primary lint surface: `redundant_pub_crate`.
- Defined functions, types, constants, or macros include `f`, `h`, `main`, `some_macro`.
- Important APIs and operations exercised include `f`, `pub`, `g`, `h`, `dummy`, `main`.

## Control Flow
- Top-level flow is organized around ``f`, `h`, `some_macro`` plus `main` or compile-only entry points.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.

## Dependencies
- Compiletest directives: `//@aux-build:proc_macros.rs`.
- Depends on the local Clippy UI `proc_macros` auxiliary crate for expansion-span scenarios.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- Uses UI auxiliary build directive `//@aux-build:proc_macros.rs` to make helper macros or crates available during the test.
- The fixture is self-contained apart from the standard prelude and Clippy lint driver.

## Risks
- Macro expansion spans are part of the fixture; moving code across expansion boundaries may create or suppress diagnostics.
- Expected behavior is tied to ``redundant_pub_crate``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 18 `//~` expectation marker(s) for `redundant_pub_crate`.
- UI directives present: `//@aux-build:proc_macros.rs`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

