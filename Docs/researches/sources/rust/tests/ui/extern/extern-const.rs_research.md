# Research: sources/rust/tests/ui/extern/extern-const.rs

## Purpose
This report covers only the listed source file. The file checks that extern const items are rejected and rustfix suggests extern static.

## Important APIs/Data Structures
Key source-level items detected:
- `const rust_dbg_static_mut: c_int; //~ ERROR extern items cannot be \`const\``
- `fn main() {`
Expected diagnostic markers include:
- `const rust_dbg_static_mut: c_int; //~ ERROR extern items cannot be \`const\``

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. The central flow goes through extern item lowering, ABI validation, foreign-item checking, extern type layout, or runtime calls through extern function pointers.

## Dependencies
- compile-flags: -g
- standard library paths via `std::`
- native link attribute(s)

## Integration Points
- Compiletest mode: run-rustfix.
- Expected diagnostics are embedded with compiletest annotations (1 diagnostic marker lines detected).

## Risks
- Diagnostic wording, labels, and span placement are part of the test contract and can fail after otherwise-correct compiler changes.

## Test/Build Signals
- //@ run-rustfix
- //@ compile-flags: -g
- Diagnostic markers counted in source: errors/explicit error text=1, warnings=0, notes/help=0.
