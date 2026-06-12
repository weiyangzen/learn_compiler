# Research: sources/rust/tests/ui/rfcs/rfc-3391-result-ffi-guarantees.rs

## Purpose
- This Rust UI test focuses on Result FFI representation guarantees. It is expected to build successfully, using a compact crate to pin compiler behavior for `rfc-3391-result-ffi-guarantees.rs`.
- Source comments describe intent: Custom "Result-like" enum for testing custom "Option-like" types are also accepted.

## Important APIs/Data Structures
- Declared items include 3 enums, 2 structs, 77 fns: `enum Z`, `struct TransparentStruct`, `enum TransparentEnum`, `struct NoField`, `fn result_ref_t`, `fn result_fn_t`, `fn result_nonnull_t`, `fn result_unique_t`, `fn result_nonzero_u8_t`, `fn result_nonzero_u16_t`, `fn result_nonzero_u32_t`, `fn result_nonzero_u64_t`, ... plus 70 more.
- Notable crate/item attributes: `#![allow(dead_code)]`, `#![deny(improper_ctypes)]`, `#![feature(ptr_internals)]`, `#[repr(transparent)]`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.

## Dependencies
- Rust paths pulled into scope: `std::num`.
- Feature gates/unstable switches: `ptr_internals`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `build-pass`.

## Risks
- Feature-gated syntax can change parser, lowering, or type-check paths; removing or stabilizing a feature gate may require revisiting this test.
- ABI/linkage details are platform-sensitive; compiletest revisions or target filters must guard unsupported configurations.

## Test/Build Signals
- Compiletest directives: `build-pass`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.

## Source-Local Evidence
- Line count: 133; non-empty lines: 114.
- Item count by scan: 82; inline diagnostic count: 0; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
