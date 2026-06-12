# Research: sources/rust/tests/ui/methods/opaque_param_in_ufc.rs

## Purpose
- This UI test exercises Rust method lookup, receiver adjustment, and call resolution for a focused language edge case.

## Important APIs/Data Structures
- Functions: `method`, `method2`, `bar`, `foo`, `main`.
- Structs: `Foo`.
- Type aliases: `Bar`.
- Impl blocks under test: `impl Foo<u32>`, `impl Foo<Bar>`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- The central control path is method candidate probing: receiver adjustment, trait/inherent candidate collection, obligation evaluation, and final call or diagnostic selection.

## Dependencies
- Unstable features enabled: `type_alias_impl_trait`.

## Integration Points
- Integrates with the UI test suite for type checking, method probe diagnostics, receiver adjustment, and trait-selection behavior.

## Risks
- Method lookup is order-sensitive; changes to autoderef/autoref, trait candidate filtering, or fallback inference can alter both accepted calls and diagnostic wording.

## Test/Build Signals
- `//@ check-pass` means type checking and analysis must succeed without full code generation expectations.
