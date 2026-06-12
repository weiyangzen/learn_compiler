# Research: sources/rust/tests/ui/rfcs/rfc-2528-type-changing-struct-update/coerce-in-base-expr.rs

## Purpose
- This Rust UI test focuses on type-changing struct update syntax and checking. It is expected to type-check successfully, using a compact crate to pin compiler behavior for `coerce-in-base-expr.rs`.
- Source comments describe intent: C needs to be told to coerce to `Box<dyn Any>`.

## Important APIs/Data Structures
- Declared items include 3 structs, 1 fn: `struct Foo`, `struct B`, `struct C`, `fn main`.
- Notable crate/item attributes: `#![feature(type_changing_struct_update)]`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.

## Dependencies
- Rust paths pulled into scope: `std::any::Any`.
- Feature gates/unstable switches: `type_changing_struct_update`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `check-pass`.

## Risks
- Feature-gated syntax can change parser, lowering, or type-check paths; removing or stabilizing a feature gate may require revisiting this test.

## Test/Build Signals
- Compiletest directives: `check-pass`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.

## Source-Local Evidence
- Line count: 27; non-empty lines: 22.
- Item count by scan: 4; inline diagnostic count: 0; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
