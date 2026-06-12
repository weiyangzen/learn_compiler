# Research: sources/rust/tests/ui/mir/inline-wrong-abi.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `call`, `call_mut`, `call_once`, `main`.
- Structs: `Foo`.
- Traits: `match`.
- Type aliases: `for`, `Output`.
- Impl blocks under test: `impl Fn<()> for Foo<T>`, `impl FnMut<()> for Foo<T>`, `impl FnOnce<()> for Foo<T>`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.
- Pattern matching drives variant discrimination, method-path parsing, or dataflow over branch-sensitive places.
- The test reaches MIR building, optimization, or validation through a compact Rust program whose observable signal is compile success, expected diagnostics, or runtime behavior.

## Dependencies
- Unstable features enabled: `fn_traits, unboxed_closures`.

## Integration Points
- Integrates with rustc MIR construction, optimization, validation, and codegen-facing regression coverage.

## Risks
- MIR optimization regressions can be silent unless the compiletest mode, panic pattern, or inline annotations continue to exercise the intended pass.

## Test/Build Signals
- The compile flags are `-Zinline-mir=yes -Zmir-opt-level=0 -Zvalidate-mir`, which are part of the behavior under test.
- Inline annotations expect diagnostics including `ERROR method `call` has an incompatible type for trait`.
