# Research: sources/rust/tests/ui/test-attrs/tests-listing-format-json.rs

## Purpose
This source is a runtime pass coverage case for test harness attributes, centered on `tests-listing-format-json` and the libtest/custom-test-framework lowering path.

## Important APIs/Data Structures
- declared items include `fn m_test`, `fn z_test`, `fn a_test`.
- notable attributes: `#[test]`.

## Control Flow
- the generated test harness discovers annotated test functions instead of a user `main` annotated tests include `m_test`, `z_test`, `a_test`.

## Dependencies
- harness directives: `compile-flags: --test`; `run-flags: --list --format json -Zunstable-options`; `only-nightly`; `normalize-stdout: "fake-test-src-base/test-attrs/" -> "$$DIR/"`; `normalize-stdout: "fake-test-src-base\\test-attrs\\" -> "$$DIR/"`.

## Integration Points
- This report should be read as a leaf UI test tied to the libtest/custom-test-framework lowering path. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration with libtest or custom test framework expansion is central; changes to test discovery, filtering, panic handling, or listing output are visible here.

## Risks
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.

## Test/Build Signals
- UI directives/signals: `no-prefer-dynamic`; `compile-flags: --test`; `run-flags: --list --format json -Zunstable-options`; `run-pass`; `check-run-results`; `only-nightly`; `normalize-stdout: "fake-test-src-base/test-attrs/" -> "$$DIR/"`; `normalize-stdout: "fake-test-src-base\\test-attrs\\" -> "$$DIR/"`.
- No in-source expected-error annotations were found; success is inferred from pass/build directives or absence of diagnostics.
- Source size: 21 line(s); this report was generated from the listed source file only.
