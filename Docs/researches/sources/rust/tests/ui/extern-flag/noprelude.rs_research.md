# Research: sources/rust/tests/ui/extern-flag/noprelude.rs

## Purpose
This report covers only the listed source file. The file checks that a noprelude extern dependency is not directly visible in the extern prelude.

## Important APIs/Data Structures
Key source-level items detected:
- `fn main() {`
Expected diagnostic markers include:
- `somedep::somefun(); //~ ERROR cannot find`

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. Compiletest supplies `--extern` options, then name resolution, prelude insertion, dependency privacy, or linking behavior determines the result.

## Dependencies
- aux-crate:noprelude:somedep=somedep.rs
- compile-flags: -Zunstable-options
- edition:2018

## Integration Points
- Expected diagnostics are embedded with compiletest annotations (1 diagnostic marker lines detected).
- The test integrates with auxiliary crates named in directives and depends on compiletest building them first.

## Risks
- Diagnostic wording, labels, and span placement are part of the test contract and can fail after otherwise-correct compiler changes.
- Auxiliary crate names and output filenames must stay aligned with compiletest conventions.

## Test/Build Signals
- //@ aux-crate:noprelude:somedep=somedep.rs
- //@ compile-flags: -Zunstable-options
- //@ edition:2018
- Diagnostic markers counted in source: errors/explicit error text=1, warnings=0, notes/help=0.
