# Research: sources/rust/tests/ui/pattern/deref-patterns/usefulness/empty-types.rs

## Purpose
Primary source comment: Test that the place behind a deref pattern is treated as maybe-invalid, and thus empty arms. In the broader `pattern` UI-test area, this test covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.
Additional source comments highlight: cannot be omitted. This is handled the same as for refs and union fields, so this leaves the.; bulk of the testing to `tests/ui/pattern/usefulness/empty-types.rs`.; FIXME(deref_patterns): On stabilization, cases for deref patterns could be worked into that file.

## Important APIs/Data Structures
- Named Rust items in this source: enum `Void`, fn `main`.
- Important tested constructs: usefulness/exhaustiveness analysis, deref-pattern experiment.
- Feature-gated surface area: `deref_patterns`.
- Enums or variants provide constructors used by pattern matching, exhaustiveness, and constructor/field-count diagnostics.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `match` arms force pattern construction, usefulness checking, exhaustiveness/unreachability analysis, and per-arm binding-mode validation.
- `let` statements place the tested syntax directly in pattern or initializer positions, often before later control flow is relevant.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: enum `Void`, fn `main`.
- Focused constructs in the file include usefulness/exhaustiveness analysis, deref-pattern experiment.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.
- Unstable feature gates used here: `deref_patterns`.
- Crate or item attributes observed include: `deny(unreachable_patterns)`.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.
- Feature-gated syntax can change as the feature evolves, making both acceptance and diagnostics unstable.
- Usefulness tests are sensitive to changes in constructor enumeration, hidden fields, non-exhaustive handling, and inhabitedness reasoning.
- Borrow-checking and binding-mode tests can shift when MIR borrowck, match ergonomics, or move analysis changes.

## Test/Build Signals
- No top-level `//@` directive is visible, so the file relies on default compile-fail UI-test behavior unless inline annotations indicate otherwise.
- Inline diagnostic annotations present: ERROR=2.
- Representative annotated diagnostics: ERROR `non-exhaustive patterns: `deref!(Some(_))` not covered`; ERROR `non-exhaustive patterns: `Some(_)` not covered`.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
