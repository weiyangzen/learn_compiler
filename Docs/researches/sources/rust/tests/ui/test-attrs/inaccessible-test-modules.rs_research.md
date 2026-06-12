# Research: sources/rust/tests/ui/test-attrs/inaccessible-test-modules.rs

## Purpose
This source is a negative diagnostic coverage case for test harness attributes, centered on `inaccessible-test-modules` and the libtest/custom-test-framework lowering path.

## Important APIs/Data Structures
- declared items include `fn baz`.
- notable attributes: `#[test]`.
- imports/crates: `use main as x;`, `use test as y;`.

## Control Flow
- the generated test harness discovers annotated test functions instead of a user `main` annotated tests include `baz` expected-error annotations pin 2 compiler error site(s).

## Dependencies
- harness directives: `edition:2015`; `compile-flags:--test`.
- source imports/crates: `use main as x;`; `use test as y;`.

## Integration Points
- This report should be read as a leaf UI test tied to the libtest/custom-test-framework lowering path. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration with libtest or custom test framework expansion is central; changes to test discovery, filtering, panic handling, or listing output are visible here.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.

## Test/Build Signals
- UI directives/signals: `edition:2015`; `compile-flags:--test`.
- expected diagnostics: ERROR=2.
- diagnostic examples: `ERROR: unresolved import `main``; `ERROR: unresolved import `test``.
- Source size: 10 line(s); this report was generated from the listed source file only.
