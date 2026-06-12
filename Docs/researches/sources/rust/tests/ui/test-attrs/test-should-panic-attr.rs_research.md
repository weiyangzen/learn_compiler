# Research: sources/rust/tests/ui/test-attrs/test-should-panic-attr.rs

## Purpose
This source is a negative diagnostic coverage case for test harness attributes, centered on `test-should-panic-attr` and the libtest/custom-test-framework lowering path.

## Important APIs/Data Structures
- declared items include `fn test1`, `fn test2`, `fn test3`, `fn test4`, `fn test5`.
- notable attributes: `#[test]`, `#[should_panic(expected)]`, `#[should_panic(expect)]`, `#[should_panic(expected(foo, bar))]`, `#[should_panic(expected = "foo", bar)]`.

## Control Flow
- the generated test harness discovers annotated test functions instead of a user `main` annotated tests include `test1` expected-error annotations pin 4 compiler error site(s).

## Dependencies
- harness directives: `compile-flags: --test`.

## Integration Points
- This report should be read as a leaf UI test tied to the libtest/custom-test-framework lowering path. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration with libtest or custom test framework expansion is central; changes to test discovery, filtering, panic handling, or listing output are visible here.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.

## Test/Build Signals
- UI directives/signals: `compile-flags: --test`; `reference: attributes.testing.should_panic.syntax`.
- expected diagnostics: ERROR=4, NOTE=8.
- diagnostic examples: `ERROR: malformed `should_panic` attribute input`; `NOTE: expected this to be of the form `expected = "..."``; `NOTE: for more information, visit`; `ERROR: malformed `should_panic` attribute input`; `NOTE: expected this to be of the form `expected = "..."``.
- Source size: 44 line(s); this report was generated from the listed source file only.
