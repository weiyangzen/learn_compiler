# Research: sources/rust/tests/ui/pattern/cross-crate-enum-pattern.rs

## Purpose
Primary source comment: Test that we can match on enum constants across crates. In the broader `pattern` UI-test area, this test covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.
Additional source comments highlight: Regression test for <https://github.com/rust-lang/rust/issues/24106>.

## Important APIs/Data Structures
- Named Rust items in this source: fn `main`.
- Important tested constructs: foreign/unsafe syntax.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: fn `main`.
- Focused constructs in the file include foreign/unsafe syntax.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.
- Auxiliary crate dependencies declared by the test: `cross-crate-enum-pattern.rs`.
- The source imports an external or auxiliary crate with `extern crate`, so name resolution crosses crate boundaries.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.
- The `aux-build` directive links this source to a companion auxiliary crate during the UI-test build.
- Runtime integration matters because the test is expected to execute, not only type-check.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Cross-crate setup must keep auxiliary crate names and exported items synchronized with this test source.

## Test/Build Signals
- Visible UI directives: //@ run-pass; //@ aux-build:cross-crate-enum-pattern.rs.
- No inline `//~` diagnostics are visible; pass/fail intent comes from directives or compile outcome.
- The `run-pass` signal means the compiled program is expected to build and execute successfully.
