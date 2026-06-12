# Research: sources/rust/tests/ui/test-attrs/test-attr-non-associated-functions.rs

## Purpose
This source is a negative diagnostic coverage case for test harness attributes, centered on `test-attr-non-associated-functions` and the libtest/custom-test-framework lowering path.

## Important APIs/Data Structures
- declared items include `struct A`, `impl A`, `fn new`, `fn recovery_witness`, `fn test`, `fn main`.
- notable attributes: `#[test]`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic annotated tests include `test` expected-error annotations pin 2 compiler error site(s).

## Dependencies
- harness directives: `compile-flags:--test`.

## Integration Points
- This report should be read as a leaf UI test tied to the libtest/custom-test-framework lowering path. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration with libtest or custom test framework expansion is central; changes to test discovery, filtering, panic handling, or listing output are visible here.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.

## Test/Build Signals
- UI directives/signals: `compile-flags:--test`; `reference: attributes.testing.test.allowed-positions`.
- expected diagnostics: ERROR=2.
- diagnostic examples: `ERROR: the `#[test]` attribute may only be used on a free function`; `ERROR: the `#[test]` attribute may only be used on a free function`.
- Source size: 24 line(s); this report was generated from the listed source file only.
