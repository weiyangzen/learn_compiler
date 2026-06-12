# Research: sources/rust/tests/ui/extern/extern_fat_drop.rs

## Purpose
This report covers only the listed source file. The file runs drop_in_place on an unsized extern-like type from an auxiliary crate.

## Important APIs/Data Structures
Key source-level items detected:
- `extern crate fat_drop;`
- `fn main() {`

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. The central flow goes through extern item lowering, ABI validation, foreign-item checking, extern type layout, or runtime calls through extern function pointers. Runtime assertions validate the expected ABI, pointer, equality, or unwinding behavior.

## Dependencies
- aux-build:fat_drop.rs
- extern crate fat_drop
- standard library paths via `std::`

## Integration Points
- Compiletest mode: run-pass.
- The test integrates with auxiliary crates named in directives and depends on compiletest building them first.

## Risks
- Runtime behavior matters, so optimizer, panic strategy, target ABI, and harness settings can affect the result.
- Auxiliary crate names and output filenames must stay aligned with compiletest conventions.

## Test/Build Signals
- //@ run-pass
- //@ aux-build:fat_drop.rs
- Diagnostic markers counted in source: errors/explicit error text=0, warnings=0, notes/help=0.
