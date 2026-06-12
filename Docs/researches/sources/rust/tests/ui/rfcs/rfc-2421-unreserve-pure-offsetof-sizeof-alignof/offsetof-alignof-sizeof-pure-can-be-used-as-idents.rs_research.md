# Research: sources/rust/tests/ui/rfcs/rfc-2421-unreserve-pure-offsetof-sizeof-alignof/offsetof-alignof-sizeof-pure-can-be-used-as-idents.rs

## Purpose
- This Rust UI test focuses on identifier availability for formerly reserved keywords. It is expected to compile and run successfully, using a compact crate to pin compiler behavior for `offsetof-alignof-sizeof-pure-can-be-used-as-idents.rs`.
- Source comments describe intent: Test that removed keywords are allowed as identifiers..

## Important APIs/Data Structures
- Declared items include 5 fns: `fn main`, `fn offsetof`, `fn alignof`, `fn sizeof`, `fn pure`.
- Notable crate/item attributes: `#![allow(dead_code)]`, `#![allow(unused_variables)]`.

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
- Line count: 15; non-empty lines: 14.
- Item count by scan: 5; inline diagnostic count: 0; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
