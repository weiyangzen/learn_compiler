# Research: sources/rust/tests/ui/extern-flag/invalid-crate-name-non-ascii.rs

## Purpose
This report covers only the listed source file. The file checks --extern crate-name validation for non-ASCII identifiers.

## Important APIs/Data Structures
Key source-level items detected:
- `fn main() {}`
Expected diagnostic markers include:
- `//~? ERROR crate name \`?????\` passed to \`--extern\` is not a valid ASCII identifier`

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. Compiletest supplies `--extern` options, then name resolution, prelude insertion, dependency privacy, or linking behavior determines the result.

## Dependencies
- compile-flags: --extern ?????=libnon_ascii.rlib

## Integration Points
- Expected diagnostics are embedded with compiletest annotations (1 diagnostic marker lines detected).

## Risks
- Diagnostic wording, labels, and span placement are part of the test contract and can fail after otherwise-correct compiler changes.

## Test/Build Signals
- //@ compile-flags: --extern ?????=libnon_ascii.rlib
- Diagnostic markers counted in source: errors/explicit error text=1, warnings=0, notes/help=0.
