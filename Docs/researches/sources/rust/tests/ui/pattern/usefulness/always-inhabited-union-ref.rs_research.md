# Research: sources/rust/tests/ui/pattern/usefulness/always-inhabited-union-ref.rs

## Purpose
Primary source comment: The precise semantics of inhabitedness with respect to unions and references is currently. In the broader `pattern` UI-test area, this test covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.
Additional source comments highlight: undecided. This test file currently checks a conservative choice.

## Important APIs/Data Structures
- Named Rust items in this source: fn `uninhab_ref`, fn `uninhab_union`, fn `match_on_uninhab`, fn `main`.
- Important tested constructs: macro expansion interaction, usefulness/exhaustiveness analysis.
- Feature-gated surface area: `never_type`.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `match` arms force pattern construction, usefulness checking, exhaustiveness/unreachability analysis, and per-arm binding-mode validation.
- Macro invocations or definitions add an expansion boundary where parser and diagnostic behavior must remain stable.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: fn `uninhab_ref`, fn `uninhab_union`, fn `match_on_uninhab`, fn `main`.
- Focused constructs in the file include macro expansion interaction, usefulness/exhaustiveness analysis.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.
- Unstable feature gates used here: `never_type`.
- Crate or item attributes observed include: `cfg_attr(exhaustive_patterns, feature(exhaustive_patterns))`, `allow(dead_code)`, `allow(unreachable_code)`.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.
- Revision annotations allow the same source to validate multiple compiler configurations or feature states.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.
- Feature-gated syntax can change as the feature evolves, making both acceptance and diagnostics unstable.
- Usefulness tests are sensitive to changes in constructor enumeration, hidden fields, non-exhaustive handling, and inhabitedness reasoning.
- Borrow-checking and binding-mode tests can shift when MIR borrowck, match ergonomics, or move analysis changes.

## Test/Build Signals
- Visible UI directives: //@ revisions: normal exhaustive_patterns.
- Inline diagnostic annotations present: ERROR=2.
- Representative annotated diagnostics: ERROR `non-exhaustive patterns: type `&!` is non-empty`; ERROR `non-exhaustive patterns: type `Foo` is non-empty`.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
