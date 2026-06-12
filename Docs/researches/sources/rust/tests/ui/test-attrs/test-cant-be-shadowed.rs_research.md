# Research: sources/rust/tests/ui/test-attrs/test-cant-be-shadowed.rs

## Purpose
This source is a successful type-check/build coverage case for test harness attributes, centered on `test-cant-be-shadowed` and the libtest/custom-test-framework lowering path.

## Important APIs/Data Structures
- declared items include `fn foo`, `fn bar`.
- notable attributes: `#[macro_use]`, `#[test]`.

## Control Flow
- the generated test harness discovers annotated test functions instead of a user `main` annotated tests include `foo`, `bar`.

## Dependencies
- harness directives: `aux-build:test_macro.rs`; `compile-flags:--test`.

## Integration Points
- This report should be read as a leaf UI test tied to the libtest/custom-test-framework lowering path. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration with libtest or custom test framework expansion is central; changes to test discovery, filtering, panic handling, or listing output are visible here.

## Risks
- auxiliary crate build order and crate metadata must remain aligned with the main test.

## Test/Build Signals
- UI directives/signals: `build-pass (FIXME(62277): could be check-pass?)`; `aux-build:test_macro.rs`; `compile-flags:--test`.
- No in-source expected-error annotations were found; success is inferred from pass/build directives or absence of diagnostics.
- Source size: 13 line(s); this report was generated from the listed source file only.
