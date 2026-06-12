# Research: sources/rust/tests/ui/extern-flag/invalid-crate-name.rs

## Purpose
This report covers only the listed source file. The file checks --extern crate-name validation for punctuation-only invalid names.

## Important APIs/Data Structures
Key source-level items detected:
- `fn main() {}`
Expected diagnostic markers include:
- `//~? ERROR crate name \`?#1%$\` passed to \`--extern\` is not a valid ASCII identifier`

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. Compiletest supplies `--extern` options, then name resolution, prelude insertion, dependency privacy, or linking behavior determines the result.

## Dependencies
- compile-flags: --extern=?#1%$

## Integration Points
- Expected diagnostics are embedded with compiletest annotations (1 diagnostic marker lines detected).

## Risks
- Diagnostic wording, labels, and span placement are part of the test contract and can fail after otherwise-correct compiler changes.

## Test/Build Signals
- //@ compile-flags: --extern=?#1%$
- Diagnostic markers counted in source: errors/explicit error text=1, warnings=0, notes/help=0.
