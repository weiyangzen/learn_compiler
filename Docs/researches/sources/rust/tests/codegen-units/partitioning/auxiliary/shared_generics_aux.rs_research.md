# Research: sources/rust/tests/codegen-units/partitioning/auxiliary/shared_generics_aux.rs

## Purpose
- Codegen-unit partitioning test that checks how functions, statics, generics, drop glue, and inlined items are assigned to CGUs.
- Source has 25 lines and lives in `sources/rust/tests/codegen-units/partitioning/auxiliary`.
- Detected 1 compiletest directive lines.
- Extracted 5 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `generic_fn`: public function declared as `pub fn generic_fn<T>(x: T, y: T) -> (T, T)`.
- `use_generic_fn_f32`: public function declared as `pub fn use_generic_fn_f32() -> (f32, f32)`.
- `drop`: function declared as `fn drop(&mut self)`.
- `Foo`: data type declared as `pub struct Foo(pub u32)`.
- Implementation block `impl Drop for Foo` supplies methods, trait behavior, or monomorphization roots.

## Control Flow
- The file is primarily a compile/codegen fixture; individual exported or private functions are compiled so test annotations can match their generated artifacts.
- Looping constructs create repeated control-flow regions or test iterator/desugaring behavior.

## Dependencies
- `//@ compile-flags: -Zshare-generics=yes -Copt-level=0`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.

## Risks
- CGU item expectations are brittle against inlining, monomorphization, symbol naming, and partitioning algorithm changes.
- Macro expansion may move spans and names away from the visible source locations asserted by the test.

## Test/Build Signals
- Directives: //@ compile-flags: -Zshare-generics=yes -Copt-level=0.

## Local Notes
- Representative directives: //@ compile-flags: -Zshare-generics=yes -Copt-level=0.
