# Research: sources/rust/tests/ui/extern/extern-prelude-no-speculative.rs

## Purpose
This report covers only the listed source file. The file checks speculative lint resolution does not load a missing extern crate that only looks like a type name.

## Important APIs/Data Structures
Key source-level items detected:
- `mod m {`
- `pub struct LooksLikeExternCrate;`
- `fn main() {`

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. The central flow goes through extern item lowering, ABI validation, foreign-item checking, extern type layout, or runtime calls through extern function pointers.

## Dependencies
- compile-flags: --extern LooksLikeExternCrate=/path/to/nowhere
- extern crate and

## Integration Points
- Compiletest mode: run-pass.

## Risks
- Runtime behavior matters, so optimizer, panic strategy, target ABI, and harness settings can affect the result.
- Auxiliary crate names and output filenames must stay aligned with compiletest conventions.

## Test/Build Signals
- //@ run-pass
- #![allow(unused_variables)]
- //@ compile-flags: --extern LooksLikeExternCrate=/path/to/nowhere
- Diagnostic markers counted in source: errors/explicit error text=0, warnings=0, notes/help=0.
