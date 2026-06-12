# Research: sources/rust/src/tools/clippy/tests/ui/cast_enum_constructor.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::cast_enum_constructor`, `clippy::fn_to_numeric_cast`. It contains 21 line(s) and 2 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `main`
- enums: `Foo`, `Bar`
- lint attribute surface: `warn(clippy::cast_enum_constructor)`, `allow(clippy::fn_to_numeric_cast, function_casts_as_integer)`

## Control Flow
- `let` bindings and local expression probes
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- No explicit imports or external crates are required beyond the compiler prelude/test harness context.

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::cast_enum_constructor`, `clippy::fn_to_numeric_cast`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- crate attribute `#![warn(clippy::cast_enum_constructor)]`
- crate attribute `#![allow(clippy::fn_to_numeric_cast, function_casts_as_integer)]`
- 2 inline diagnostic expectation anchor(s)

