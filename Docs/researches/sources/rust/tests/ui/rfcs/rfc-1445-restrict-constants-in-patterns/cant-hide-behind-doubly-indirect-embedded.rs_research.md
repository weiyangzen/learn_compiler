# Research: sources/rust/tests/ui/rfcs/rfc-1445-restrict-constants-in-patterns/cant-hide-behind-doubly-indirect-embedded.rs

## Purpose
- This Rust UI test focuses on structural-match restrictions for constants in patterns. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `cant-hide-behind-doubly-indirect-embedded.rs`.
- Source comments describe intent: This is part of a set of tests exploring the different ways a / structural-match ADT might try to hold a / non-structural-match in hidden manner that lets matches.

## Important APIs/Data Structures
- Declared items include 2 structs, 1 const, 1 fn: `struct NoDerive`, `struct WrapInline`, `const WRAP_DOUBLY_INDIRECT_INLINE`, `fn main`.
- Notable crate/item attributes: `#[derive(PartialEq, Eq)]`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `^ ERROR constant of non-structural type `NoDerive` in a pattern`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover match arms and pattern checking; runtime assertions/macros: `panic!`, `println!`.
- Inline `//~` annotations identify the exact statements or items expected to produce diagnostics, so control-flow changes can affect stderr normalization.

## Dependencies
- The file depends primarily on the Rust standard prelude and compiletest harness directives in its own source.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Expected diagnostics are embedded inline rather than inferred from external documentation; stderr baselines must stay aligned with these annotations.

## Risks
- Diagnostic wording, span placement, and suggestion applicability are brittle because the test asserts specific compiler errors or notes in source annotations.

## Test/Build Signals
- No explicit `//@` mode directive appears, so the default UI compile/check behavior applies.
- Inline diagnostic annotations: 1 total (1 error-oriented, 0 warning-oriented, 0 note/help-oriented by text scan).
- Runtime/check assertions or macros observed: `panic!`, `println!`.

## Source-Local Evidence
- Line count: 26; non-empty lines: 20.
- Item count by scan: 4; inline diagnostic count: 1; directive count: 0.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
