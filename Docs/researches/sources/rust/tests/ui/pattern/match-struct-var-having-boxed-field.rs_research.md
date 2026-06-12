# Research: sources/rust/tests/ui/pattern/match-struct-var-having-boxed-field.rs

## Purpose
Primary source comment: Regression test for <https://github.com/rust-lang/rust/issues/21033>. In the broader `pattern` UI-test area, this test covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.

## Important APIs/Data Structures
- Named Rust items in this source: enum `E`, fn `main`.
- Important tested constructs: box patterns, match ergonomics binding modes.
- Feature-gated surface area: `box_patterns`.
- Enums or variants provide constructors used by pattern matching, exhaustiveness, and constructor/field-count diagnostics.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `match` arms force pattern construction, usefulness checking, exhaustiveness/unreachability analysis, and per-arm binding-mode validation.
- `let` statements place the tested syntax directly in pattern or initializer positions, often before later control flow is relevant.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: enum `E`, fn `main`.
- Focused constructs in the file include box patterns, match ergonomics binding modes.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.
- Unstable feature gates used here: `box_patterns`.
- Crate or item attributes observed include: `allow(unused_mut)`, `allow(unused_variables)`.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.
- Runtime integration matters because the test is expected to execute, not only type-check.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Feature-gated syntax can change as the feature evolves, making both acceptance and diagnostics unstable.

## Test/Build Signals
- Visible UI directives: //@ run-pass.
- No inline `//~` diagnostics are visible; pass/fail intent comes from directives or compile outcome.
- The `run-pass` signal means the compiled program is expected to build and execute successfully.
