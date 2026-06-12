# Research: sources/rust/tests/ui/extern-flag/noprelude-and-prelude.rs

## Purpose
This report covers only the listed source file. The file checks that a later normal --extern can place a previously noprelude crate into extern prelude.

## Important APIs/Data Structures
Key source-level items detected:
- `fn main() {`

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. Compiletest supplies `--extern` options, then name resolution, prelude insertion, dependency privacy, or linking behavior determines the result.

## Dependencies
- aux-crate:noprelude:somedep=somedep.rs
- compile-flags: -Zunstable-options --extern somedep
- edition:2018

## Integration Points
- Compiletest mode: check-pass.
- The test integrates with auxiliary crates named in directives and depends on compiletest building them first.

## Risks
- Auxiliary crate names and output filenames must stay aligned with compiletest conventions.

## Test/Build Signals
- //@ check-pass
- //@ aux-crate:noprelude:somedep=somedep.rs
- //@ compile-flags: -Zunstable-options --extern somedep
- //@ edition:2018
- Diagnostic markers counted in source: errors/explicit error text=0, warnings=0, notes/help=0.
