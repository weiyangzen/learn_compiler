# Research: sources/rust/tests/ui/rfcs/rfc-2005-default-binding-mode/general.rs

## Purpose
- This Rust UI test focuses on match ergonomics and default binding mode behavior. It is expected to compile and run successfully, and contains inline expected diagnostics, using a compact crate to pin compiler behavior for `general.rs`.
- Source comments describe intent: FIXME(tschottdorf): #44912. / let x = &Some((3, 3)); / let _: &i32 = match x {.

## Important APIs/Data Structures
- Declared items include 17 fns, 1 struct, 1 const: `fn some_or_wildcard`, `fn none_or_wildcard`, `fn some_or_ref_none`, `fn ref_some_or_none`, `fn some_or_self`, `fn multiple_deref`, `fn match_with_or`, `fn nested_mixed`, `fn nested_mixed_multiple_deref_1`, `fn nested_mixed_multiple_deref_2`, `fn new_mutable_reference`, `fn let_implicit_ref_binding`, ... plus 7 more.
- Notable crate/item attributes: `#![allow(unused_variables)]`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `^ WARN value assigned to `b` is never read`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover match arms and pattern checking; runtime assertions/macros: `println!`, `assert_eq!`.
- Inline `//~` annotations identify the exact statements or items expected to produce diagnostics, so control-flow changes can affect stderr normalization.

## Dependencies
- The file depends primarily on the Rust standard prelude and compiletest harness directives in its own source.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `run-pass`.
- Expected diagnostics are embedded inline rather than inferred from external documentation; stderr baselines must stay aligned with these annotations.

## Risks
- Diagnostic wording, span placement, and suggestion applicability are brittle because the test asserts specific compiler errors or notes in source annotations.
- Runtime assertions or drop-order checks can become flaky only if evaluation order, optimization, or panic location behavior changes.

## Test/Build Signals
- Compiletest directives: `run-pass`.
- Inline diagnostic annotations: 1 total (0 error-oriented, 1 warning-oriented, 0 note/help-oriented by text scan).
- Runtime/check assertions or macros observed: `println!`, `assert_eq!`.

## Source-Local Evidence
- Line count: 250; non-empty lines: 217.
- Item count by scan: 19; inline diagnostic count: 1; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
