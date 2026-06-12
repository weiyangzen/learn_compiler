# Research: sources/rust/tests/ui/rfcs/rfc-2008-non-exhaustive/improper_ctypes/same_crate_proper.rs

## Purpose
- This Rust UI test focuses on non-exhaustive struct, enum, variant, and uninhabited-type semantics. It is expected to type-check successfully, using a compact crate to pin compiler behavior for `same_crate_proper.rs`.
- Source comments describe intent: This test checks that non-exhaustive types with `#[repr(C)]` are considered proper within / the defining crate. / Unit structs aren't tested here because they will trigger `improper_ctypes` anyway..

## Important APIs/Data Structures
- Declared items include 2 enums, 3 structs, 5 fns: `enum NonExhaustiveEnum`, `struct NormalStruct`, `struct UnitStruct`, `struct TupleStruct`, `enum NonExhaustiveVariants`, `fn non_exhaustive_enum`, `fn non_exhaustive_normal_struct`, `fn non_exhaustive_tuple_struct`, `fn non_exhaustive_variant`, `fn main`.
- Notable crate/item attributes: `#![deny(improper_ctypes)]`, `#[non_exhaustive]`, `#[repr(C)]`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.

## Dependencies
- The file depends primarily on the Rust standard prelude and compiletest harness directives in its own source.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `check-pass`.

## Risks
- ABI/linkage details are platform-sensitive; compiletest revisions or target filters must guard unsupported configurations.

## Test/Build Signals
- Compiletest directives: `check-pass`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.

## Source-Local Evidence
- Line count: 48; non-empty lines: 40.
- Item count by scan: 10; inline diagnostic count: 0; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
