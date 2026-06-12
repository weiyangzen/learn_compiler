# Research: sources/rust/src/tools/clippy/tests/ui/borrow_deref_ref.rs
## Purpose
This file is a Clippy UI test fixture centered on the `borrow_deref_ref` scenario. It contains 197 line(s) and 9 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `main`, `one_help`, `bar`, `foo`, `just_returning`, `dont_lint_proc_macro`, `issue_13584`, `read`, `issue_14934`, `async_main`, `for_each_city`
- structs: `S`, `Struct`
- enums: `File`
- traits: `Trait`
- impl targets: `io::Read`, `Struct`, `Trait`
- lint attribute surface: `allow(dead_code, unused_variables)`

## Control Flow
- `match` arm selection
- `for` iteration
- `let` bindings and local expression probes
- `async` functions/blocks
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- import `proc_macros::with_span`
- import `std::{fs, io}`
- import `std::pin::Pin`
- external crate `proc_macros`

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Build order includes file-declared auxiliary crates before compiling this fixture.
- Interacts with proc-macro expansion before lint analysis.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.
- Raw pointers/unsafe expressions are intentional probes; simplifying them can remove the lint trigger or crash reproducer.

## Test/Build Signals
- compiletest directive `@aux-build: proc_macros.rs`
- crate attribute `#![allow(dead_code, unused_variables)]`
- 9 inline diagnostic expectation anchor(s)
- depends on an auxiliary crate build declared in the file header

