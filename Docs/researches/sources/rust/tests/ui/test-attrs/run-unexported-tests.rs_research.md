# Research: sources/rust/tests/ui/test-attrs/run-unexported-tests.rs

## Purpose
This source is a UI harness coverage case for test harness attributes, centered on `run-unexported-tests` and the libtest/custom-test-framework lowering path.

## Important APIs/Data Structures
- declared items include `fn exported`, `fn unexported`.
- notable attributes: `#[test]`.

## Control Flow
- the generated test harness discovers annotated test functions instead of a user `main` annotated tests include `unexported`.

## Dependencies
- harness directives: `compile-flags:--test`.

## Integration Points
- This report should be read as a leaf UI test tied to the libtest/custom-test-framework lowering path. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration with libtest or custom test framework expansion is central; changes to test discovery, filtering, panic handling, or listing output are visible here.

## Risks
- the main risk is accidental broadening or narrowing of the compiler behavior that the small UI case isolates.

## Test/Build Signals
- UI directives/signals: `run-fail`; `compile-flags:--test`; `check-stdout`.
- No in-source expected-error annotations were found; success is inferred from pass/build directives or absence of diagnostics.
- Source size: 12 line(s); this report was generated from the listed source file only.
