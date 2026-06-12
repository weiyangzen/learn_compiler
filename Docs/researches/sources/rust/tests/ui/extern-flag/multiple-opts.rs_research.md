# Research: sources/rust/tests/ui/extern-flag/multiple-opts.rs

## Purpose
This report covers only the listed source file. The file checks interaction of multiple --extern options, especially noprelude behavior with private dependency metadata.

## Important APIs/Data Structures
Key source-level items detected:
- `pub mod m {`
- `extern crate somedep;`
- `pub struct PublicType {`
- `fn main() {`
Expected diagnostic markers include:
- `somedep::somefun(); //~ ERROR cannot find`

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. Compiletest supplies `--extern` options, then name resolution, prelude insertion, dependency privacy, or linking behavior determines the result.

## Dependencies
- aux-crate:priv,noprelude:somedep=somedep.rs
- compile-flags: -Zunstable-options
- edition:2018
- extern crate somedep

## Integration Points
- Expected diagnostics are embedded with compiletest annotations (1 diagnostic marker lines detected).
- The test integrates with auxiliary crates named in directives and depends on compiletest building them first.

## Risks
- Diagnostic wording, labels, and span placement are part of the test contract and can fail after otherwise-correct compiler changes.
- Auxiliary crate names and output filenames must stay aligned with compiletest conventions.

## Test/Build Signals
- //@ aux-crate:priv,noprelude:somedep=somedep.rs
- //@ compile-flags: -Zunstable-options
- //@ edition:2018
- #![warn(exported_private_dependencies)]
- Diagnostic markers counted in source: errors/explicit error text=1, warnings=0, notes/help=0.
