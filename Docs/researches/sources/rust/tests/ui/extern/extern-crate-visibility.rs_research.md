# Research: sources/rust/tests/ui/extern/extern-crate-visibility.rs

## Purpose
This report covers only the listed source file. The file checks visibility and glob-import behavior for private and public extern crate items in edition 2015.

## Important APIs/Data Structures
Key source-level items detected:
- `mod foo {`
- `extern crate core;`
- `fn f() {`
- `mod core {} // Check that private crates are not glob imported`
- `mod bar {`
- `pub extern crate core;`
- `mod baz {`
- `fn main() {}`
Expected diagnostic markers include:
- `use foo::core::cell; //~ ERROR crate import \`core\` is private`
- `foo::core::cell::Cell::new(0); //~ ERROR crate import \`core\` is private`

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. The central flow goes through extern item lowering, ABI validation, foreign-item checking, extern type layout, or runtime calls through extern function pointers.

## Dependencies
- edition:2015
- extern crate core
- core library paths via `core::`

## Integration Points
- Expected diagnostics are embedded with compiletest annotations (2 diagnostic marker lines detected).

## Risks
- Diagnostic wording, labels, and span placement are part of the test contract and can fail after otherwise-correct compiler changes.
- Auxiliary crate names and output filenames must stay aligned with compiletest conventions.

## Test/Build Signals
- //@ edition:2015
- Diagnostic markers counted in source: errors/explicit error text=2, warnings=0, notes/help=0.
