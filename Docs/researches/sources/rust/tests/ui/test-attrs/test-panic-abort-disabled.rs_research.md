# Research: sources/rust/tests/ui/test-attrs/test-panic-abort-disabled.rs

## Purpose
This source is a UI harness coverage case for test harness attributes, centered on `test-panic-abort-disabled` and the libtest/custom-test-framework lowering path.

## Important APIs/Data Structures
- declared items include `fn it_works`, `fn it_panics`.
- notable attributes: `#[test]`, `#[should_panic]`.

## Control Flow
- the generated test harness discovers annotated test functions instead of a user `main` annotated tests include `it_works`, `it_panics`.

## Dependencies
- harness directives: `compile-flags: --test -Cpanic=abort -Zpanic-abort-tests=no`; `run-flags: --test-threads=1`; `needs-unwind`; `needs-subprocess`.

## Integration Points
- This report should be read as a leaf UI test tied to the libtest/custom-test-framework lowering path. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration with libtest or custom test framework expansion is central; changes to test discovery, filtering, panic handling, or listing output are visible here.

## Risks
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.

## Test/Build Signals
- UI directives/signals: `no-prefer-dynamic`; `compile-flags: --test -Cpanic=abort -Zpanic-abort-tests=no`; `run-flags: --test-threads=1`; `needs-unwind`; `needs-subprocess`.
- No in-source expected-error annotations were found; success is inferred from pass/build directives or absence of diagnostics.
- Source size: 21 line(s); this report was generated from the listed source file only.
