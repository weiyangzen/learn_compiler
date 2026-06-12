# Research: sources/rust/src/tools/clippy/tests/ui/ref_binding_to_reference.rs
## Purpose
- This source is a focused Clippy UI coverage for `ref_binding_to_reference`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 31 expects `ref_binding_to_reference` near `Some(ref x) => x,`; line 38 expects `ref_binding_to_reference` near `Some(ref x) => {`; line 50 expects `ref_binding_to_reference` near `Some(ref x) => m2!(x),`; line 56 expects `ref_binding_to_reference` near `let _ = |&ref x: &&String| {`.

## Important APIs/Data Structures
- Primary lint surface: `ref_binding_to_reference`.
- Suppressed helper lints: `needless_borrowed_reference`, `explicit_auto_deref`.
- Defined functions, types, constants, or macros include `f1`, `main`, `f2`, `f`, `check_expect_suppression`, `S`, `T1`, `m2`, `m3`.
- Important APIs and operations exercised include `f1`, `main`, `String::new`, `m3!`, `m2!`, `f`, `check_expect_suppression`.

## Control Flow
- Top-level flow is organized around ``f1`, `f2`, `f`, `check_expect_suppression`, `S`, `T1`` plus `main` or compile-only entry points.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.
- The UI harness is told not to apply rustfix because suggestions are intentionally overlapping, ambiguous, or otherwise unfixable.

## Dependencies
- Compiletest directives: `//@no-rustfix`.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- The fixture is self-contained apart from the standard prelude and Clippy lint driver.

## Risks
- Macro expansion spans are part of the fixture; moving code across expansion boundaries may create or suppress diagnostics.
- Rustfix output is deliberately disabled, so changing suggestion applicability may require updating test directives and stderr expectations.
- Expected behavior is tied to ``ref_binding_to_reference``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 7 `//~` expectation marker(s) for `ref_binding_to_reference`.
- UI directives present: `//@no-rustfix`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- Rustfix is explicitly disabled for this fixture.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

