# Research: sources/rust/tests/ui/diagnostic_namespace/do_not_recommend/proc-macro-span.rs

## Purpose
Exercises the `#[diagnostic::do_not_recommend]` namespace and how it suppresses or validates suggestion behavior. In-file comments add: Regression test for https://github.com/rust-lang/rust/issues/156759.

## Important APIs/Data Structures
Primary Rust items: `struct Arg`, `fn f`.

## Control Flow
annotated source lines intentionally trigger compiler diagnostics; `for` loops participate in pattern, iterator, or drop-scope checks; macros or procedural macros are part of the diagnostic surface.

## Dependencies
Compiletest directives: revisions: current next; ignore-compare-mode-next-solver (explicit revisions); compile-flags: --crate-type=lib; [next] compile-flags: -Znext-solver; edition: 2024; proc-macro: proc_macro_repro.rs. Source-level dependencies: extern crate proc_macro_repro.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. Attribute parser changes may alter warning-vs-error behavior or accidentally accept malformed diagnostic metadata. The test depends on auxiliary crate build order and metadata being visible to the downstream test.

## Test/Build Signals
Expected diagnostic annotations: ERROR=1. Representative annotations: ERROR: mutable reference to C++ type requires a pin. Build/test controls: revisions: current next; ignore-compare-mode-next-solver (explicit revisions); compile-flags: --crate-type=lib; [next] compile-flags: -Znext-solver; edition: 2024.
