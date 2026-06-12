# Research: sources/rust/tests/ui/test-attrs/test-on-not-fn.rs

## Purpose
This source is a negative diagnostic coverage case for test harness attributes, centered on `test-on-not-fn` and the libtest/custom-test-framework lowering path.

## Important APIs/Data Structures
- declared items include `trait Foo`, `impl Foo`, `const FOO`, `static BAR`, `enum MyUnit`, `struct NewI32`, `union Spooky`, `struct MoreAttrs`, `fn real_test`, `fn foo`, `fn bar`.
- notable attributes: `#[test]`, `#[repr(C, align(64))]`, `#[derive(Copy, Clone, Debug)]`, `#[cfg(test)]`.

## Control Flow
- the generated test harness discovers annotated test functions instead of a user `main` annotated tests include `real_test`, `bar` const contexts or const trait syntax force evaluation/type-checking in const-sensitive phases expected-error annotations pin 11 compiler error site(s).

## Dependencies
- harness directives: `compile-flags: --test`.

## Integration Points
- This report should be read as a leaf UI test tied to the libtest/custom-test-framework lowering path. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration with libtest or custom test framework expansion is central; changes to test discovery, filtering, panic handling, or listing output are visible here.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.

## Test/Build Signals
- UI directives/signals: `compile-flags: --test`; `reference: attributes.testing.test.allowed-positions`.
- expected diagnostics: ERROR=11, WARN=1.
- diagnostic examples: `ERROR: : the `#[test]` attribute may only be used on a free function`; `ERROR: : the `#[test]` attribute may only be used on a free function`; `ERROR: : the `#[test]` attribute may only be used on a free function`; `ERROR: : the `#[test]` attribute may only be used on a free function`; `ERROR: : the `#[test]` attribute may only be used on a free function`.
- Source size: 81 line(s); this report was generated from the listed source file only.
