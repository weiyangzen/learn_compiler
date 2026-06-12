# Research: sources/rust/tests/ui/test-attrs/test-runner-hides-main.rs

## Purpose
This source is a runtime pass coverage case for test harness attributes, centered on `test-runner-hides-main` and the libtest/custom-test-framework lowering path.

## Important APIs/Data Structures
- declared items include `fn main`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic.

## Dependencies
- harness directives: `compile-flags:--test`.

## Integration Points
- This report should be read as a leaf UI test tied to the libtest/custom-test-framework lowering path. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration with libtest or custom test framework expansion is central; changes to test discovery, filtering, panic handling, or listing output are visible here.

## Risks
- the main risk is accidental broadening or narrowing of the compiler behavior that the small UI case isolates.

## Test/Build Signals
- UI directives/signals: `run-pass`; `compile-flags:--test`.
- No in-source expected-error annotations were found; success is inferred from pass/build directives or absence of diagnostics.
- Source size: 5 line(s); this report was generated from the listed source file only.
