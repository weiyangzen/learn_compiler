# Research: sources/rust/tests/ui/extern/extern-crate-rename.rs

## Purpose
This report covers only the listed source file. The file checks duplicate name detection when extern crate renaming collides with an existing import.

## Important APIs/Data Structures
Key source-level items detected:
- `extern crate m1;`
- `extern crate m2 as m1; //~ ERROR is defined multiple times`
- `fn main() {}`
Expected diagnostic markers include:
- `extern crate m2 as m1; //~ ERROR is defined multiple times`

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. The central flow goes through extern item lowering, ABI validation, foreign-item checking, extern type layout, or runtime calls through extern function pointers.

## Dependencies
- aux-build:m1.rs
- aux-build:m2.rs
- extern crate m1
- extern crate m2

## Integration Points
- Expected diagnostics are embedded with compiletest annotations (1 diagnostic marker lines detected).
- The test integrates with auxiliary crates named in directives and depends on compiletest building them first.

## Risks
- Diagnostic wording, labels, and span placement are part of the test contract and can fail after otherwise-correct compiler changes.
- Auxiliary crate names and output filenames must stay aligned with compiletest conventions.

## Test/Build Signals
- //@ aux-build:m1.rs
- //@ aux-build:m2.rs
- //@ reference: items.extern-crate.as
- Diagnostic markers counted in source: errors/explicit error text=1, warnings=0, notes/help=0.
