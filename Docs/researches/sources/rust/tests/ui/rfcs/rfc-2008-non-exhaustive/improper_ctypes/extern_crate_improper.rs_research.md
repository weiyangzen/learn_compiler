# Research: sources/rust/tests/ui/rfcs/rfc-2008-non-exhaustive/improper_ctypes/extern_crate_improper.rs

## Purpose
- This Rust UI test focuses on non-exhaustive struct, enum, variant, and uninhabited-type semantics. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `extern_crate_improper.rs`.
- Source comments describe intent: This test checks that non-exhaustive types with `#[repr(C)]` from an extern crate are considered / improper. / These should pass without remark, as they're C-compatible, despite being "non-exhaustive"..

## Important APIs/Data Structures
- Declared items include 10 fns: `fn non_exhaustive_enum`, `fn non_exhaustive_normal_struct`, `fn non_exhaustive_unit_struct`, `fn non_exhaustive_tuple_struct`, `fn non_exhaustive_variant`, `fn non_exhaustive_c_compat_enum`, `fn non_exhaustive_c_compat_enum_ret`, `fn struct_w_non_exhaustive_c_like_enum`, `fn struct_w_non_exhaustive_c_like_enum_ret`, `fn main`.
- Notable crate/item attributes: `#![deny(improper_ctypes)]`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `^ ERROR `extern` block uses type `NonExhaustiveEnum`, which is not FFI-safe`, `^ ERROR `extern` block uses type `NormalStruct`, which is not FFI-safe`, `^ ERROR `extern` block uses type `UnitStruct`, which is not FFI-safe`, `^ ERROR `extern` block uses type `TupleStruct`, which is not FFI-safe`, `^ ERROR `extern` block uses type `NonExhaustiveVariants`, which is not FFI-safe`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Inline `//~` annotations identify the exact statements or items expected to produce diagnostics, so control-flow changes can affect stderr normalization.

## Dependencies
- Compile-test auxiliary crates: `types.rs`.
- External crates imported in the test crate: `types`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `aux-build:types.rs`.
- Auxiliary build outputs must be available before this test is compiled, tying it to the neighboring auxiliary crate names listed above.
- Expected diagnostics are embedded inline rather than inferred from external documentation; stderr baselines must stay aligned with these annotations.

## Risks
- Diagnostic wording, span placement, and suggestion applicability are brittle because the test asserts specific compiler errors or notes in source annotations.
- Auxiliary crate coupling means crate names, visibility, and metadata flags must remain consistent across files.
- ABI/linkage details are platform-sensitive; compiletest revisions or target filters must guard unsupported configurations.

## Test/Build Signals
- Compiletest directives: `aux-build:types.rs`.
- Inline diagnostic annotations: 5 total (5 error-oriented, 0 warning-oriented, 0 note/help-oriented by text scan).

## Source-Local Evidence
- Line count: 35; non-empty lines: 29.
- Item count by scan: 10; inline diagnostic count: 5; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
