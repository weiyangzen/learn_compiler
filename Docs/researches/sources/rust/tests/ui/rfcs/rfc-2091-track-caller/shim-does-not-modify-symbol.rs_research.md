# Research: sources/rust/tests/ui/rfcs/rfc-2091-track-caller/shim-does-not-modify-symbol.rs

## Purpose
- This Rust UI test focuses on track_caller propagation, restrictions, and caller-location behavior. It is expected to compile and run successfully, using a compact crate to pin compiler behavior for `shim-does-not-modify-symbol.rs`.
- Source comments describe intent: The shim that is generated for a function annotated with `#[track_caller]` should not inherit / attributes that modify its symbol name. Failing to remove these attributes from the shim / leads to errors like `symbol `foo` is already defined`..

## Important APIs/Data Structures
- Declared items include 4 fns: `fn foo`, `fn bar`, `fn baz`, `fn main`.
- Notable crate/item attributes: `#![feature(rustc_attrs)]`, `#[unsafe(no_mangle)]`, `#[track_caller]`, `#[unsafe(export_name = "bar")]`, `#[rustc_std_internal_symbol]`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover unsafe function or ABI boundaries.

## Dependencies
- Feature gates/unstable switches: `rustc_attrs`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `run-pass`.

## Risks
- Feature-gated syntax can change parser, lowering, or type-check paths; removing or stabilizing a feature gate may require revisiting this test.
- Runtime assertions or drop-order checks can become flaky only if evaluation order, optimization, or panic location behavior changes.
- Caller-location propagation is sensitive to MIR optimization, inlining, shims, trait dispatch, and macro expansion.

## Test/Build Signals
- Compiletest directives: `run-pass`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.

## Source-Local Evidence
- Line count: 26; non-empty lines: 21.
- Item count by scan: 4; inline diagnostic count: 0; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
