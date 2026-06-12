# Research: sources/rust/tests/ui/test-attrs/test-function-signature.rs

## Purpose
This source is a negative diagnostic coverage case for test harness attributes, centered on `test-function-signature` and the libtest/custom-test-framework lowering path.

## Important APIs/Data Structures
- declared items include `fn foo`, `fn bar`, `fn baz`, `fn lifetime_generic`, `fn type_generic`, `fn const_generic`, `fn nested`, `fn foo`.
- notable attributes: `#[test]`.

## Control Flow
- the generated test harness discovers annotated test functions instead of a user `main` annotated tests include `foo`, `bar`, `baz`, `lifetime_generic`, `type_generic`, `const_generic` const contexts or const trait syntax force evaluation/type-checking in const-sensitive phases expected-error annotations pin 5 compiler error site(s).

## Dependencies
- harness directives: `compile-flags: --test`.

## Integration Points
- This report should be read as a leaf UI test tied to the libtest/custom-test-framework lowering path. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration with libtest or custom test framework expansion is central; changes to test discovery, filtering, panic handling, or listing output are visible here.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.

## Test/Build Signals
- UI directives/signals: `compile-flags: --test`; `reference: attributes.testing.test.allowed-positions`.
- expected diagnostics: ERROR=5.
- diagnostic examples: `ERROR: the trait bound `i32: Termination` is not satisfied`; `ERROR: functions used as tests can not have any arguments`; `ERROR: functions used as tests can not have any non-lifetime generic parameters`; `ERROR: functions used as tests can not have any non-lifetime generic parameters`; `ERROR: functions used as tests can not have any arguments`.
- Source size: 32 line(s); this report was generated from the listed source file only.
