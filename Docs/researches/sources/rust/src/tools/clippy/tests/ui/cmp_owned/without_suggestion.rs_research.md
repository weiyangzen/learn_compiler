# Research: sources/rust/src/tools/clippy/tests/ui/cmp_owned/without_suggestion.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::unnecessary_operation`, `clippy::implicit_clone`. It contains 78 line(s) and 3 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `main`, `eq`, `to_owned`, `borrow`, `from`
- structs: `Foo`, `Baz`, `Bar`, `U32Wrapper`
- type aliases: `Owned`
- constants/statics: `FOO`
- impl targets: `Foo`, `Baz`, `Bar`, `U32Wrapper`, `u32`
- lint attribute surface: `allow(clippy::unnecessary_operation)`, `allow(clippy::implicit_clone)`

## Control Flow
- `for` iteration
- `let` bindings and local expression probes
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- No explicit imports or external crates are required beyond the compiler prelude/test harness context.

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::unnecessary_operation`, `clippy::implicit_clone`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- crate attribute `#![allow(clippy::unnecessary_operation)]`
- crate attribute `#![allow(clippy::implicit_clone)]`
- 3 inline diagnostic expectation anchor(s)

