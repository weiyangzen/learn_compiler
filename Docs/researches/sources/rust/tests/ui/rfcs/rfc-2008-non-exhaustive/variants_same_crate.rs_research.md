# Research: sources/rust/tests/ui/rfcs/rfc-2008-non-exhaustive/variants_same_crate.rs

## Purpose
- This Rust UI test focuses on non-exhaustive struct, enum, variant, and uninhabited-type semantics. It is expected to compile and run successfully, using a compact crate to pin compiler behavior for `variants_same_crate.rs`.

## Important APIs/Data Structures
- Declared items include 1 enum, 1 fn: `enum NonExhaustiveVariants`, `fn main`.
- Notable crate/item attributes: `#[non_exhaustive] Unit,`, `#[non_exhaustive] Tuple(u32),`, `#[non_exhaustive] Struct { field: u32 }`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover match arms and pattern checking.

## Dependencies
- The file depends primarily on the Rust standard prelude and compiletest harness directives in its own source.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `run-pass`.

## Risks
- Runtime assertions or drop-order checks can become flaky only if evaluation order, optimization, or panic location behavior changes.

## Test/Build Signals
- Compiletest directives: `run-pass`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.

## Source-Local Evidence
- Line count: 18; non-empty lines: 15.
- Item count by scan: 2; inline diagnostic count: 0; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
