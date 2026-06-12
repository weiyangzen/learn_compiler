# Research: sources/rust/tests/ui/extern/extern-crate-multiple-missing.rs

## Purpose
This report covers only the listed source file. The file checks that multiple unresolved extern crate items each emit one primary resolution error.

## Important APIs/Data Structures
Key source-level items detected:
- `extern crate bar; //~ ERROR can't find crate for \`bar\``
- `extern crate foo; //~ ERROR can't find crate for \`foo\``
- `fn main() {`
Expected diagnostic markers include:
- `extern crate bar; //~ ERROR can't find crate for \`bar\``
- `extern crate foo; //~ ERROR can't find crate for \`foo\``

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. The central flow goes through extern item lowering, ABI validation, foreign-item checking, extern type layout, or runtime calls through extern function pointers.

## Dependencies
- extern crate bar
- extern crate foo

## Integration Points
- Expected diagnostics are embedded with compiletest annotations (2 diagnostic marker lines detected).

## Risks
- Diagnostic wording, labels, and span placement are part of the test contract and can fail after otherwise-correct compiler changes.
- Auxiliary crate names and output filenames must stay aligned with compiletest conventions.

## Test/Build Signals
- No explicit compiletest header directive; result is inferred from embedded error annotations or default UI behavior.
- Diagnostic markers counted in source: errors/explicit error text=2, warnings=0, notes/help=0.
