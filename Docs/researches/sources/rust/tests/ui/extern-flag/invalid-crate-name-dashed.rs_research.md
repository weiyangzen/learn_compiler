# Research: sources/rust/tests/ui/extern-flag/invalid-crate-name-dashed.rs

## Purpose
This report covers only the listed source file. The file checks --extern crate-name validation for dashed names and the underscore help suggestion.

## Important APIs/Data Structures
Key source-level items detected:
- `fn main() {}`
Expected diagnostic markers include:
- `//~? ERROR crate name \`my-awesome-library\` passed to \`--extern\` is not a valid ASCII identifier`
- `//~? HELP consider replacing the dashes with underscores: \`my_awesome_library\``

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. Compiletest supplies `--extern` options, then name resolution, prelude insertion, dependency privacy, or linking behavior determines the result.

## Dependencies
- compile-flags: --extern=my-awesome-library=libawesome.rlib

## Integration Points
- Expected diagnostics are embedded with compiletest annotations (2 diagnostic marker lines detected).

## Risks
- Diagnostic wording, labels, and span placement are part of the test contract and can fail after otherwise-correct compiler changes.

## Test/Build Signals
- //@ compile-flags: --extern=my-awesome-library=libawesome.rlib
- Diagnostic markers counted in source: errors/explicit error text=1, warnings=0, notes/help=1.
