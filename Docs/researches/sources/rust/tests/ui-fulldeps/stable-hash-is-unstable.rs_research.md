# Research: sources/rust/tests/ui-fulldeps/stable-hash-is-unstable.rs

## Purpose
This fulldeps test documents that stable hashing APIs remain compiler-internal/unstable and are rejected or gated as expected for ordinary test code. Compiletest directives include `compile-flags: -Zdeduplicate-diagnostics=yes`. Expected diagnostic annotations are present, so the file is at least partly a negative UI test.

## Important APIs/Data Structures
- foreign block `extern crate rustc_data_structures;`
- foreign block `extern crate rustc_macros;`
- foreign block `extern crate rustc_middle;`
- struct `struct Test`
- function `fn main()`
- import `use rustc_macros::StableHash`
- crate dependency `extern crate rustc_data_structures`
- crate dependency `extern crate rustc_macros`
- crate dependency `extern crate rustc_middle`
- attributes include `#[derive(StableHash)]`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- Negative flow is driven by 5 expected diagnostic annotation(s), so success means the compiler rejects or warns at the intended locations.

## Dependencies
- compiletest directive `compile-flags: -Zdeduplicate-diagnostics=yes`
- declares `extern crate rustc_data_structures`
- declares `extern crate rustc_macros`
- declares `extern crate rustc_middle`
- imports `use rustc_macros::StableHash`

## Integration Points
- Integrates with compiletest as a narrow regression case; the file path and directives determine whether it is checked, built, or run.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- Diagnostic wording/span drift is a risk because stderr annotations usually compare exact labels and locations.

## Test/Build Signals
- Primary test signals: `compile-flags: -Zdeduplicate-diagnostics=yes`
- Expected diagnostics are part of the pass condition (5 annotation(s) found).
- The source has 30 line(s), keeping the regression surface compact and reviewable.
