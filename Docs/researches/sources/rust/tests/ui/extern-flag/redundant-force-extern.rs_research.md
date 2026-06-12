# Research: sources/rust/tests/ui/extern-flag/redundant-force-extern.rs

## Purpose
This report covers only the listed source file. The file checks that explicitly declaring a force-loaded extern crate is accepted.

## Important APIs/Data Structures
Key source-level items detected:
- `extern crate panic_handler;`
- `fn foo() {}`

## Control Flow
The file is primarily compile-time input; control flow is whatever rustc reaches while parsing, resolving, and type-checking it. Compiletest supplies `--extern` options, then name resolution, prelude insertion, dependency privacy, or linking behavior determines the result.

## Dependencies
- ignore-cross-compile (needs dylibs and compiletest doesn't have a more specific header)
- aux-crate:force:panic_handler=panic_handler.rs
- compile-flags: -Zunstable-options --crate-type dylib
- edition:2018
- crate attribute `#![no_std]`
- extern crate panic_handler

## Integration Points
- Compiletest mode: check-pass.
- The test integrates with auxiliary crates named in directives and depends on compiletest building them first.

## Risks
- Auxiliary crate names and output filenames must stay aligned with compiletest conventions.

## Test/Build Signals
- //@ check-pass
- //@ ignore-cross-compile (needs dylibs and compiletest doesn't have a more specific header)
- //@ aux-crate:force:panic_handler=panic_handler.rs
- //@ compile-flags: -Zunstable-options --crate-type dylib
- //@ edition:2018
- #![no_std]
- Diagnostic markers counted in source: errors/explicit error text=0, warnings=0, notes/help=0.
