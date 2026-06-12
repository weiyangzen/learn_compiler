# Research: sources/rust/tests/ui/test-attrs/decl-macro-test.rs

## Purpose
This source is a successful type-check/build coverage case for test harness attributes, centered on `decl-macro-test` and the libtest/custom-test-framework lowering path. It enables `decl_macro`.

## Important APIs/Data Structures
- declared items include `fn test`, `fn test`.
- unstable features: `decl_macro`.
- notable attributes: `#[test]`.

## Control Flow
- the generated test harness discovers annotated test functions instead of a user `main` annotated tests include `test`.

## Dependencies
- harness directives: `compile-flags: --test`.
- feature gates: `decl_macro`.

## Integration Points
- This report should be read as a leaf UI test tied to the libtest/custom-test-framework lowering path. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration with libtest or custom test framework expansion is central; changes to test discovery, filtering, panic handling, or listing output are visible here.

## Risks
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.

## Test/Build Signals
- UI directives/signals: `check-pass`; `compile-flags: --test`.
- No in-source expected-error annotations were found; success is inferred from pass/build directives or absence of diagnostics.
- Source size: 22 line(s); this report was generated from the listed source file only.
