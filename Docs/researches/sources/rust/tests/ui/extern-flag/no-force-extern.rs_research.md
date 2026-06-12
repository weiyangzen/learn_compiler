# Research: sources/rust/tests/ui/extern-flag/no-force-extern.rs

## Purpose
This report covers only the listed source file. The file contrasts force-extern behavior by showing that a non-forced panic handler aux crate is not linked automatically.

## Important APIs/Data Structures
Key source-level items detected:
- `fn foo() {} //~ ERROR \`main\` function not found in crate \`no_force_extern\``
Expected diagnostic markers include:
- `fn foo() {} //~ ERROR \`main\` function not found in crate \`no_force_extern\``
- `//~? ERROR \`#[panic_handler]\` function required, but not found`
- `//~? ERROR unwinding panics are not supported without std`

## Control Flow
The file is primarily compile-time input; control flow is whatever rustc reaches while parsing, resolving, and type-checking it. Compiletest supplies `--extern` options, then name resolution, prelude insertion, dependency privacy, or linking behavior determines the result.

## Dependencies
- aux-crate:panic_handler=panic_handler.rs
- ignore-cross-compile (needs dylibs and compiletest doesn't have a more specific header)
- // compile_flags: -Zunstable-options --crate-type dylib
- edition: 2018
- crate attribute `#![no_std]`

## Integration Points
- Expected diagnostics are embedded with compiletest annotations (3 diagnostic marker lines detected).
- The test integrates with auxiliary crates named in directives and depends on compiletest building them first.

## Risks
- Diagnostic wording, labels, and span placement are part of the test contract and can fail after otherwise-correct compiler changes.
- Auxiliary crate names and output filenames must stay aligned with compiletest conventions.

## Test/Build Signals
- //@ aux-crate:panic_handler=panic_handler.rs
- //@ ignore-cross-compile (needs dylibs and compiletest doesn't have a more specific header)
- // compile_flags: -Zunstable-options --crate-type dylib
- //@ dont-check-compiler-stderr
- //@ edition: 2018
- #![no_std]
- Diagnostic markers counted in source: errors/explicit error text=3, warnings=0, notes/help=0.
