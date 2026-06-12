# Research: sources/rust/src/tools/clippy/tests/ui/pub_without_shorthand.rs
## Purpose
- This source is a focused Clippy UI coverage for `pub_without_shorthand`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 15 expects `pub_without_shorthand` near `pub(in self) fn b() {}`; line 20 expects `pub_without_shorthand` near `pub(in super) fn d() {}`; line 25 expects `pub_without_shorthand` near `pub(in crate) fn m() {}`.

## Important APIs/Data Structures
- Primary lint surface: `pub_without_shorthand`.
- Suppressed helper lints: `needless_pub_self`.
- Imports and external crates: `extern crate proc_macros`.
- Defined functions, types, constants, or macros include `c`.
- Important APIs and operations exercised include `pub`, `a`, `b`, `c`, `d`, `e`, `f`, `k`, `m`, `l`, `g`, `h`, `i`, `j`.

## Control Flow
- Top-level flow is organized around ``c`` plus `main` or compile-only entry points.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.

## Dependencies
- Compiletest directives: `//@aux-build:proc_macros.rs`.
- Rust dependencies are visible through imports: `extern crate proc_macros`.
- Depends on the local Clippy UI `proc_macros` auxiliary crate for expansion-span scenarios.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- Uses UI auxiliary build directive `//@aux-build:proc_macros.rs` to make helper macros or crates available during the test.
- External surface in this file is limited to `extern crate proc_macros`.

## Risks
- Macro expansion spans are part of the fixture; moving code across expansion boundaries may create or suppress diagnostics.
- Expected behavior is tied to ``pub_without_shorthand``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 3 `//~` expectation marker(s) for `pub_without_shorthand`.
- UI directives present: `//@aux-build:proc_macros.rs`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

