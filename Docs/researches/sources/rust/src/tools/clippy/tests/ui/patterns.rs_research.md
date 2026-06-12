# Research: sources/rust/src/tools/clippy/tests/ui/patterns.rs
## Purpose
- This source is a focused Clippy UI coverage touching `uninlined_format_args, single_match` behavior. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 13 expects `redundant_pattern` near `y @ _ => (),`; line 29 expects `redundant_pattern` near `ref mut x @ _ => {`; line 38 expects `redundant_pattern` near `ref x @ _ => println!("vec: {:?}", x),`.

## Important APIs/Data Structures
- Suppressed helper lints: `uninlined_format_args`, `single_match`.
- Imports and external crates: `extern crate proc_macros`.
- Defined functions, types, constants, or macros include `main`.
- Important APIs and operations exercised include `main`, `x.push`, `println!`.

## Control Flow
- The file is mostly declarative and relies on attributes, type definitions, or macro expansion rather than complex runtime flow.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.

## Dependencies
- Compiletest directives: `//@aux-build:proc_macros.rs`.
- Rust dependencies are visible through imports: `extern crate proc_macros`.
- Depends on the local Clippy UI `proc_macros` auxiliary crate for expansion-span scenarios.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- Uses UI auxiliary build directive `//@aux-build:proc_macros.rs` to make helper macros or crates available during the test.
- External surface in this file is limited to `extern crate proc_macros`.

## Risks
- Macro expansion spans are part of the fixture; moving code across expansion boundaries may create or suppress diagnostics.

## Test/Build Signals
- Contains 3 `//~` expectation marker(s) for `redundant_pattern`.
- UI directives present: `//@aux-build:proc_macros.rs`.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

