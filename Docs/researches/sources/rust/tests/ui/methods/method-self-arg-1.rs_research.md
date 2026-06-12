# Research: sources/rust/tests/ui/methods/method-self-arg-1.rs

## Purpose
- This test focuses on receiver forms and self-argument lowering for inherent or trait methods.
- Source comments emphasize: Test method calls with self as an argument cannot subvert type checking.
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `bar`, `main`.
- Structs: `Foo`.
- Type aliases: `checking`.
- Impl blocks under test: `impl Foo`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- The central control path is method candidate probing: receiver adjustment, trait/inherent candidate collection, obligation evaluation, and final call or diagnostic selection.

## Dependencies
- No external crate dependency is declared; the test depends only on the Rust language constructs in this file and compiletest itself.

## Integration Points
- Integrates with the UI test suite for type checking, method probe diagnostics, receiver adjustment, and trait-selection behavior.

## Risks
- Method lookup is order-sensitive; changes to autoderef/autoref, trait candidate filtering, or fallback inference can alter both accepted calls and diagnostic wording.

## Test/Build Signals
- Compiletest directives present in the file define its harness mode: `//@ dont-require-annotations: NOTE`.
- Inline annotations expect diagnostics including `ERROR mismatched types`, `NOTE expected `&Foo`, found `Foo``, `NOTE expected `&Foo`, found `&{integer}``, `NOTE expected reference `&Foo``, `NOTE found reference `&{integer}``.
