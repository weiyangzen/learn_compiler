# Research: sources/rust/tests/ui/pattern/bindings-after-at/pat-at-same-name-both.rs

## Purpose
Primary source comment: Test that `binding @ subpat` acts as a product context with respect to duplicate binding names. In the broader `pattern` UI-test area, this test covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.
Additional source comments highlight: The code that is tested here lives in resolve (see `resolve_pattern_inner`).

## Important APIs/Data Structures
- Named Rust items in this source: fn `main`, fn `f`.
- Important tested constructs: `@` bindings, or-patterns, match ergonomics binding modes.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `match` arms force pattern construction, usefulness checking, exhaustiveness/unreachability analysis, and per-arm binding-mode validation.
- `let` statements place the tested syntax directly in pattern or initializer positions, often before later control flow is relevant.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: fn `main`, fn `f`.
- Focused constructs in the file include `@` bindings, or-patterns, match ergonomics binding modes.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.

## Test/Build Signals
- No top-level `//@` directive is visible, so the file relies on default compile-fail UI-test behavior unless inline annotations indicate otherwise.
- Inline diagnostic annotations present: ERROR=12.
- Representative annotated diagnostics: ERROR `identifier `a` is bound more than once in this parameter list`; ERROR `identifier `a` is bound more than once in this parameter list`; ERROR `identifier `a` is bound more than once in the same pattern`.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
