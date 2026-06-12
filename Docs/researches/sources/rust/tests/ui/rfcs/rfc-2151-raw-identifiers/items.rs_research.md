# Research: sources/rust/tests/ui/rfcs/rfc-2151-raw-identifiers/items.rs

## Purpose
- This Rust UI test focuses on raw identifier parsing and name resolution. It is expected to compile and run successfully, using a compact crate to pin compiler behavior for `items.rs`.

## Important APIs/Data Structures
- Declared items include 3 structs, 1 trait, 3 fns: `struct IntWrapper`, `struct HasKeywordField`, `struct Generic`, `trait Trait`, `fn r`, `fn r`, `fn main`.
- Notable crate/item attributes: `#[derive(Debug, PartialEq, Eq)]`, `#[derive(Debug, Ord, PartialOrd, PartialEq, Eq, Hash, Copy, Clone, Default)]`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover match arms and pattern checking; runtime assertions/macros: `assert_eq!`, `format!`.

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
- Runtime/check assertions or macros observed: `assert_eq!`, `format!`.

## Source-Local Evidence
- Line count: 32; non-empty lines: 25.
- Item count by scan: 7; inline diagnostic count: 0; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
