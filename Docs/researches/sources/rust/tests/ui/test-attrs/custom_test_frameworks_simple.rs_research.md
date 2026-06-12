# Research: sources/rust/tests/ui/test-attrs/custom_test_frameworks_simple.rs

## Purpose
Checks run with a custom test framework and indexed test functions. The file is a runtime pass coverage case for test harness attributes, centered on `custom-test-frameworks-simple` and the libtest/custom-test-framework lowering path. It enables `custom_test_frameworks`.

## Important APIs/Data Structures
- declared items include `fn foo_runner`, `fn test1`, `fn test2`.
- unstable features: `custom_test_frameworks`.
- notable attributes: `#[cfg(test)]`, `#[test_case]`.

## Control Flow
- the generated test harness discovers annotated test functions instead of a user `main` annotated tests include `test1`, `test2`.

## Dependencies
- harness directives: `compile-flags: --test`.
- feature gates: `custom_test_frameworks`.

## Integration Points
- This report should be read as a leaf UI test tied to the libtest/custom-test-framework lowering path. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration with libtest or custom test framework expansion is central; changes to test discovery, filtering, panic handling, or listing output are visible here.

## Risks
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.

## Test/Build Signals
- UI directives/signals: `Checks run with a custom test framework and indexed test functions.`; `compile-flags: --test`; `run-pass`.
- No in-source expected-error annotations were found; success is inferred from pass/build directives or absence of diagnostics.
- Source size: 24 line(s); this report was generated from the listed source file only.
