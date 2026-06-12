# Research: sources/rust/tests/ui/test-attrs/test-filter-multiple.rs

## Purpose
This source is a runtime pass coverage case for test harness attributes, centered on `test-filter-multiple` and the libtest/custom-test-framework lowering path.

## Important APIs/Data Structures
- declared items include `fn test1`, `fn test2`, `fn test3`.
- notable attributes: `#[test]`.

## Control Flow
- the generated test harness discovers annotated test functions instead of a user `main` annotated tests include `test1`, `test2`, `test3`.

## Dependencies
- harness directives: `compile-flags: --test`; `run-flags: --test-threads=1 test1 test2`; `normalize-stdout: "finished in \d+\.\d+s" -> "finished in $$TIME"`; `needs-threads`.

## Integration Points
- This report should be read as a leaf UI test tied to the libtest/custom-test-framework lowering path. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration with libtest or custom test framework expansion is central; changes to test discovery, filtering, panic handling, or listing output are visible here.

## Risks
- the main risk is accidental broadening or narrowing of the compiler behavior that the small UI case isolates.

## Test/Build Signals
- UI directives/signals: `run-pass`; `compile-flags: --test`; `run-flags: --test-threads=1 test1 test2`; `check-run-results`; `normalize-stdout: "finished in \d+\.\d+s" -> "finished in $$TIME"`; `needs-threads`.
- No in-source expected-error annotations were found; success is inferred from pass/build directives or absence of diagnostics.
- Source size: 17 line(s); this report was generated from the listed source file only.
