# Research: sources/rust/tests/ui/extern/extern-only-quotes-issue-147365.rs

## Purpose
This report covers only the listed source file. The file regresses invalid quote-only ABI strings without triggering debug assertions.

## Important APIs/Data Structures
Key source-level items detected:
- `fn main() {}`
Expected diagnostic markers include:
- `extern "'" {} //~ ERROR invalid ABI: found \`'\``
- `extern "''" {} //~ ERROR invalid ABI: found \`''\``
- `extern "'''" {} //~ ERROR invalid ABI: found \`'''\``

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. The central flow goes through extern item lowering, ABI validation, foreign-item checking, extern type layout, or runtime calls through extern function pointers.

## Dependencies
- needs-rustc-debug-assertions

## Integration Points
- Expected diagnostics are embedded with compiletest annotations (3 diagnostic marker lines detected).

## Risks
- Diagnostic wording, labels, and span placement are part of the test contract and can fail after otherwise-correct compiler changes.

## Test/Build Signals
- //@ needs-rustc-debug-assertions
- Diagnostic markers counted in source: errors/explicit error text=3, warnings=0, notes/help=0.
