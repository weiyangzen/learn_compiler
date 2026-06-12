# Research: sources/rust/src/tools/miri/tests/fail/panic/double_panic.rs

## Purpose
This failing test exercises Miri panic and unwind handling, including abort mode, bad unwind paths, double panic, thread-local drops, and no_std panic entry points. The file is a failing regression case named `double-panic`, so its observable signal is whether Miri accepts or rejects that scenario under the harness. Key exercised mechanisms include panic, and abort.

## Important APIs/data structures
Declared items: `fn drop(&mut self)`, `fn main()`, and `type Foo`. Important exercised APIs/constructs: `panic`, and `abort`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `drop`, and `panic`.

## Dependencies
Imports/modules: none beyond the Rust prelude and items declared in the file. Semantic dependencies include `panic`, and `abort`.

## Integration points
Miri compiletest fail harness and stderr pattern matching.

## Risks
Panic tests depend on panic strategy, unwind support, and drop order, so harness flags and target defaults are part of the behavior being validated.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
