# Research: sources/rust/tests/ui/rfcs/rfc-2091-track-caller/error-with-naked.rs

## Purpose
- This Rust UI test focuses on track_caller propagation, restrictions, and caller-location behavior. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `error-with-naked.rs`.

## Important APIs/Data Structures
- Declared items include 3 fns, 1 struct: `fn f`, `struct S`, `fn g`, `fn main`.
- Notable crate/item attributes: `#[track_caller] //~ ERROR [E0736]`, `#[unsafe(naked)]`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `ERROR [E0736]`, `^ ERROR `#[track_caller]` can only be used with the Rust ABI`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover unsafe function or ABI boundaries.
- Inline `//~` annotations identify the exact statements or items expected to produce diagnostics, so control-flow changes can affect stderr normalization.

## Dependencies
- Rust paths pulled into scope: `std::arch::naked_asm`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `needs-asm-support`.
- Expected diagnostics are embedded inline rather than inferred from external documentation; stderr baselines must stay aligned with these annotations.

## Risks
- Diagnostic wording, span placement, and suggestion applicability are brittle because the test asserts specific compiler errors or notes in source annotations.
- ABI/linkage details are platform-sensitive; compiletest revisions or target filters must guard unsupported configurations.
- Caller-location propagation is sensitive to MIR optimization, inlining, shims, trait dispatch, and macro expansion.

## Test/Build Signals
- Compiletest directives: `needs-asm-support`.
- Inline diagnostic annotations: 2 total (2 error-oriented, 0 warning-oriented, 0 note/help-oriented by text scan).

## Source-Local Evidence
- Line count: 27; non-empty lines: 22.
- Item count by scan: 4; inline diagnostic count: 2; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
