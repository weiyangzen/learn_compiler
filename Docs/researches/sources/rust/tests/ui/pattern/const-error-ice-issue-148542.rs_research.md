# Research: sources/rust/tests/ui/pattern/const-error-ice-issue-148542.rs

## Purpose
Primary source comment: Regression test for #148542. In the broader `pattern` UI-test area, this test covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.
Additional source comments highlight: Ensure we don't ICE with "Invalid `ConstKind` for `const_to_pat`: {const error}".

## Important APIs/Data Structures
- Named Rust items in this source: fn `foo`, fn `main`.
- Important tested constructs: slice/rest patterns.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `match` arms force pattern construction, usefulness checking, exhaustiveness/unreachability analysis, and per-arm binding-mode validation.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: fn `foo`, fn `main`.
- Focused constructs in the file include slice/rest patterns.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.
- Edition directives or edition-sensitive syntax connect this test to migration and compatibility behavior.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.

## Test/Build Signals
- Visible UI directives: //@ edition: 2021.
- Inline diagnostic annotations present: ERROR=1.
- Representative annotated diagnostics: ERROR ``&` without an explicit lifetime name cannot be used here`.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
