# Research: sources/rust/tests/ui/rfcs/rfc-2093-infer-outlives/enum.rs

## Purpose
- This Rust UI test focuses on inferred outlives requirements for nominal types. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `enum.rs`.
- Source comments describe intent: Needs an explicit where clause stating outlives condition. (RFC 2093) / Type T needs to outlive lifetime 'a. / Type U needs to outlive lifetime 'b.

## Important APIs/Data Structures
- Declared items include 2 enums, 2 structs, 1 fn: `enum Foo`, `struct Bar`, `enum Ying`, `struct Yang`, `fn main`.
- Notable crate/item attributes: `#![feature(rustc_attrs)]`, `#[rustc_dump_inferred_outlives]`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `ERROR rustc_dump_inferred_outlives`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Inline `//~` annotations identify the exact statements or items expected to produce diagnostics, so control-flow changes can affect stderr normalization.

## Dependencies
- Feature gates/unstable switches: `rustc_attrs`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Expected diagnostics are embedded inline rather than inferred from external documentation; stderr baselines must stay aligned with these annotations.

## Risks
- Diagnostic wording, span placement, and suggestion applicability are brittle because the test asserts specific compiler errors or notes in source annotations.
- Feature-gated syntax can change parser, lowering, or type-check paths; removing or stabilizing a feature gate may require revisiting this test.

## Test/Build Signals
- No explicit `//@` mode directive appears, so the default UI compile/check behavior applies.
- Inline diagnostic annotations: 1 total (1 error-oriented, 0 warning-oriented, 0 note/help-oriented by text scan).

## Source-Local Evidence
- Line count: 27; non-empty lines: 21.
- Item count by scan: 5; inline diagnostic count: 1; directive count: 0.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
