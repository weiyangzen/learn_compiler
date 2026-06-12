# Research: sources/rust/tests/ui/test-attrs/terse.rs

## Purpose
This source is a UI harness coverage case for test harness attributes, centered on `terse` and the libtest/custom-test-framework lowering path.

## Important APIs/Data Structures
- declared items include `fn abc`, `fn foo`, `fn foo2`.
- notable attributes: `#[test]`.

## Control Flow
- the generated test harness discovers annotated test functions instead of a user `main` annotated tests include `abc`, `foo`, `foo2`, `f0`, `f1`, `f2`, `f3`, `f4`.

## Dependencies
- harness directives: `compile-flags: --test`; `run-flags: --test-threads=1 --quiet`; `normalize-stdout: "finished in \d+\.\d+s" -> "finished in $$TIME"`; `needs-threads`; `needs-unwind`.

## Integration Points
- This report should be read as a leaf UI test tied to the libtest/custom-test-framework lowering path. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration with libtest or custom test framework expansion is central; changes to test discovery, filtering, panic handling, or listing output are visible here.

## Risks
- the main risk is accidental broadening or narrowing of the compiler behavior that the small UI case isolates.

## Test/Build Signals
- UI directives/signals: `compile-flags: --test`; `run-fail`; `run-flags: --test-threads=1 --quiet`; `check-run-results`; `exec-env:RUST_BACKTRACE=0`; `normalize-stdout: "finished in \d+\.\d+s" -> "finished in $$TIME"`; `needs-threads`; `needs-unwind`.
- No in-source expected-error annotations were found; success is inferred from pass/build directives or absence of diagnostics.
- Source size: 125 line(s); this report was generated from the listed source file only.
