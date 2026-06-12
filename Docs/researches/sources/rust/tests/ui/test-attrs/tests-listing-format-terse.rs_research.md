# Research: sources/rust/tests/ui/test-attrs/tests-listing-format-terse.rs

## Purpose
This source is a runtime pass coverage case for test harness attributes, centered on `tests-listing-format-terse` and the libtest/custom-test-framework lowering path.

## Important APIs/Data Structures
- declared items include `fn m_test`, `fn z_test`, `fn a_test`.
- notable attributes: `#[test]`.

## Control Flow
- the generated test harness discovers annotated test functions instead of a user `main` annotated tests include `m_test`, `z_test`, `a_test`.

## Dependencies
- harness directives: `compile-flags: --test`; `run-flags: --list --format terse`.

## Integration Points
- This report should be read as a leaf UI test tied to the libtest/custom-test-framework lowering path. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration with libtest or custom test framework expansion is central; changes to test discovery, filtering, panic handling, or listing output are visible here.

## Risks
- the main risk is accidental broadening or narrowing of the compiler behavior that the small UI case isolates.

## Test/Build Signals
- UI directives/signals: `no-prefer-dynamic`; `compile-flags: --test`; `run-flags: --list --format terse`; `run-pass`; `check-run-results`.
- No in-source expected-error annotations were found; success is inferred from pass/build directives or absence of diagnostics.
- Source size: 18 line(s); this report was generated from the listed source file only.
