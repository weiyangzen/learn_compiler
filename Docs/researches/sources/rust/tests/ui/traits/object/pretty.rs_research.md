# Research: sources/rust/tests/ui/traits/object/pretty.rs

## Purpose

`sources/rust/tests/ui/traits/object/pretty.rs` is a Rust compiler UI test covering trait object semantics. It is structured as a compile-fail UI test for the trait system/type checker rather than as reusable library code. The source comments call out: Test for pretty-printing trait object types.; trait FixedGeneric2<'a>: Super<Assoc = &'a u8> {} // Unsound!.

## Important APIs and Data Structures

Traits: `object`, `Super`, `Any`, `Fixed`, `FixedSub`, `FixedStatic`, `SuperGeneric`, `AnyGeneric`, plus 6 more. Type aliases: `Assoc`, `Assoc2`, `bound`. Functions: `dyn_super`, `dyn_any`, `dyn_fixed`, `dyn_fixed_multi`, `dyn_fixed_sub`, `dyn_fixed_static`, `dyn_super_generic`, `dyn_any_generic`, plus 8 more.

## Control Flow

Compilation reaches `main`, where the test constructs values, invokes methods/functions, or forces coercions so rustc must evaluate the targeted obligations. Helper functions such as `dyn_super`, `dyn_any`, `dyn_fixed`, `dyn_fixed_multi`, `dyn_fixed_sub`, `dyn_fixed_static` provide the concrete obligation sites. Trait definitions and bounds establish the solver goals that are expected to pass, fail, remain ambiguous, or avoid overflow. Inline `//~` annotations pin the expected diagnostic locations, so control flow includes both type checking and stderr comparison.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior. Changing spans, wording-sensitive annotations, or the number/order of expected diagnostics can cause false failures or hide a regression.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/object/pretty.rs`: compile-fail UI test with 14 expected error annotations, 1 warning annotations. There are no top-level compiletest directives, so default UI-test behavior and inline annotations are the main signal. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
