# Research: sources/rust/tests/ui/pattern/match-errors-derived-error-suppression.rs

## Purpose
Primary source comment: Regression test for <https://github.com/rust-lang/rust/issues/5100>. In the broader `pattern` UI-test area, this test covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.

## Important APIs/Data Structures
- Named Rust items in this source: enum `A`, fn `main`.
- Important tested constructs: box patterns.
- Feature-gated surface area: `box_patterns`.
- Enums or variants provide constructors used by pattern matching, exhaustiveness, and constructor/field-count diagnostics.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `match` arms force pattern construction, usefulness checking, exhaustiveness/unreachability analysis, and per-arm binding-mode validation.
- `let` statements place the tested syntax directly in pattern or initializer positions, often before later control flow is relevant.
- Loop or conditional constructs exercise pattern grammar in control-flow heads as well as body parsing/recovery.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: enum `A`, fn `main`.
- Focused constructs in the file include box patterns.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.
- Unstable feature gates used here: `box_patterns`.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.
- Feature-gated syntax can change as the feature evolves, making both acceptance and diagnostics unstable.

## Test/Build Signals
- Visible UI directives: //@ dont-require-annotations: NOTE.
- Inline diagnostic annotations present: ERROR=7, NOTE=15.
- Representative annotated diagnostics: ERROR `mismatched types`; NOTE `expected `(bool, bool)`, found `A``; NOTE `expected tuple `(bool, bool)``.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
