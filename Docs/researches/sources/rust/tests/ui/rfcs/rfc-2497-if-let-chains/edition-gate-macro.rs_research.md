# Research: sources/rust/tests/ui/rfcs/rfc-2497-if-let-chains/edition-gate-macro.rs

## Purpose
- This Rust UI test focuses on if-let chains parsing, gating, lowering, and runtime behavior. It is expected to compile and run successfully, using a compact crate to pin compiler behavior for `edition-gate-macro.rs`.
- Source comments describe intent: Compiletest doesn't specify the needed --extern flags to make `extern crate` unneccessary / Edition 2021 drop behaviour / Edition 2024 drop behaviour.

## Important APIs/Data Structures
- Declared items include 2 structs, 7 fns: `struct DropOrderCollector`, `struct LoudDrop`, `fn drop`, `fn print`, `fn some_loud`, `fn validate`, `fn with_macro_2021`, `fn with_macro_2024`, `fn main`.
- Notable crate/item attributes: `#![allow(dead_code)]`, `#[derive(Default)]`, `#[track_caller]`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover destructor ordering; runtime assertions/macros: `println!`, `assert!`.

## Dependencies
- Compile-test auxiliary crates: `macro-in-2021.rs`, `macro-in-2024.rs`.
- External crates imported in the test crate: `macro_in_2021`, `macro_in_2024`.
- Rust paths pulled into scope: `std::unreachable as never`, `std::cell::RefCell`, `std::convert::TryInto`.
- Harness compile flags: `-Z lint-mir -Z validate-mir`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `revisions: edition2021 edition2024`; `compile-flags: -Z lint-mir -Z validate-mir`; `[edition2021] edition: 2021`; `[edition2024] edition: 2024`; `aux-build:macro-in-2021.rs`; `aux-build:macro-in-2024.rs`; `run-pass`.
- Auxiliary build outputs must be available before this test is compiled, tying it to the neighboring auxiliary crate names listed above.

## Risks
- Runtime assertions or drop-order checks can become flaky only if evaluation order, optimization, or panic location behavior changes.
- Auxiliary crate coupling means crate names, visibility, and metadata flags must remain consistent across files.
- ABI/linkage details are platform-sensitive; compiletest revisions or target filters must guard unsupported configurations.
- Caller-location propagation is sensitive to MIR optimization, inlining, shims, trait dispatch, and macro expansion.

## Test/Build Signals
- Compiletest directives: `revisions: edition2021 edition2024`; `compile-flags: -Z lint-mir -Z validate-mir`; `[edition2021] edition: 2021`; `[edition2024] edition: 2024`; `aux-build:macro-in-2021.rs`; `aux-build:macro-in-2024.rs`; `run-pass`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.
- Runtime/check assertions or macros observed: `println!`, `assert!`.

## Source-Local Evidence
- Line count: 76; non-empty lines: 64.
- Item count by scan: 9; inline diagnostic count: 0; directive count: 7.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
