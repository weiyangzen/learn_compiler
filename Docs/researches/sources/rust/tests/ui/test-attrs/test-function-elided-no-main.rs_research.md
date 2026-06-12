# Research: sources/rust/tests/ui/test-attrs/test-function-elided-no-main.rs

## Purpose
Test that #[test] functions are elided when not running tests, causing missing main error The file is a negative diagnostic coverage case for test harness attributes, centered on `test-function-elided-no-main` and the libtest/custom-test-framework lowering path.

## Important APIs/Data Structures
- declared items include `fn main`.
- notable attributes: `#[test]`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic annotated tests include `main` expected-error annotations pin 1 compiler error site(s).

## Dependencies
- no external crate dependency is declared in the source; it depends on the Rust UI harness and standard prelude/core language behavior.

## Integration Points
- This report should be read as a leaf UI test tied to the libtest/custom-test-framework lowering path. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration with libtest or custom test framework expansion is central; changes to test discovery, filtering, panic handling, or listing output are visible here.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.

## Test/Build Signals
- UI directives/signals: `Test that #[test] functions are elided when not running tests, causing missing main error`.
- expected diagnostics: ERROR=1.
- diagnostic examples: `ERROR: `main` function not found in crate `test_function_elided_no_main``.
- Source size: 8 line(s); this report was generated from the listed source file only.
