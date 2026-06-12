# Research: sources/rust/src/tools/clippy/tests/ui/cast_lossless_integer_unfixable.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::cast_lossless`. It contains 17 line(s) and 0 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `issue15348`
- macros/proc macros: `zero`
- lint attribute surface: `warn(clippy::cast_lossless)`

## Control Flow
- `let` bindings and local expression probes

## Dependencies
- No explicit imports or external crates are required beyond the compiler prelude/test harness context.

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::cast_lossless`.

## Risks
- The fixture is small but pattern-sensitive; refactoring may accidentally erase the expression shape that the lint is meant to exercise.

## Test/Build Signals
- compiletest directive `@check-pass`
- crate attribute `#![warn(clippy::cast_lossless)]`

