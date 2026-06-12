# Research: sources/rust/tests/ui/pattern/rfc-3637-guard-patterns/only-resolve-top-level-guard-expr-once-ice-141265.rs

## Purpose
Primary source comment: Regression test for <https://github.com/rust-lang/rust/issues/141265>. In the broader `pattern` UI-test area, this test covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.
Additional source comments highlight: Make sure expressions in top-level guard patterns are only resolved once.

## Important APIs/Data Structures
- Named Rust items in this source: fn `main`.
- Important tested constructs: guard-pattern experiment.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- Loop or conditional constructs exercise pattern grammar in control-flow heads as well as body parsing/recovery.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: fn `main`.
- Focused constructs in the file include guard-pattern experiment.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.

## Test/Build Signals
- No top-level `//@` directive is visible, so the file relies on default compile-fail UI-test behavior unless inline annotations indicate otherwise.
- Inline diagnostic annotations present: ERROR=5.
- Representative annotated diagnostics: ERROR `expected identifier, found keyword `else``; ERROR `missing `in` in `for` loop`; ERROR `cannot find value `b` in this scope`.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
