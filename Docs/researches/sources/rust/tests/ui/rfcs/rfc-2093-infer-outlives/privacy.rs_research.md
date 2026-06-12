# Research: sources/rust/tests/ui/rfcs/rfc-2093-infer-outlives/privacy.rs

## Purpose
- This Rust UI test focuses on inferred outlives requirements for nominal types. It is expected to compile and run successfully, using a compact crate to pin compiler behavior for `privacy.rs`.
- Source comments describe intent: Test that we do not get a privacy error here.  Initially, we did, / because we inferred an outlives predciate of `<Foo<'a> as / Private>::Out: 'a`, but the private trait is -- well -- private,.

## Important APIs/Data Structures
- Declared items include 1 struct, 1 trait, 1 type, 1 fn: `struct Foo`, `trait Private`, `type Out`, `fn main`.
- Notable crate/item attributes: `#![allow(dead_code)]`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.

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
- Line count: 20; non-empty lines: 15.
- Item count by scan: 4; inline diagnostic count: 0; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
