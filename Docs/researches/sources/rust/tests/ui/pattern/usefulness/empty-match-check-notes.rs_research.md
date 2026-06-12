# Research: sources/rust/tests/ui/pattern/usefulness/empty-match-check-notes.rs

## Purpose
Primary source comment: This tests a match with no arms on various types, and checks NOTEs. In the broader `pattern` UI-test area, this test covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.

## Important APIs/Data Structures
- Named Rust items in this source: enum `EmptyEnum`, fn `empty_enum`, fn `empty_foreign_enum`, fn `empty_foreign_enum_private`, fn `main`.
- Important tested constructs: foreign/unsafe syntax, usefulness/exhaustiveness analysis.
- Feature-gated surface area: `never_type`.
- Enums or variants provide constructors used by pattern matching, exhaustiveness, and constructor/field-count diagnostics.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `match` arms force pattern construction, usefulness checking, exhaustiveness/unreachability analysis, and per-arm binding-mode validation.
- `let` statements place the tested syntax directly in pattern or initializer positions, often before later control flow is relevant.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: enum `EmptyEnum`, fn `empty_enum`, fn `empty_foreign_enum`, fn `empty_foreign_enum_private`, fn `main`.
- Focused constructs in the file include foreign/unsafe syntax, usefulness/exhaustiveness analysis.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.
- Unstable feature gates used here: `never_type`.
- Auxiliary crate dependencies declared by the test: `empty.rs`.
- The source imports an external or auxiliary crate with `extern crate`, so name resolution crosses crate boundaries.
- Crate or item attributes observed include: `cfg_attr(exhaustive_patterns, feature(exhaustive_patterns))`, `deny(unreachable_patterns)`.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.
- The `aux-build` directive links this source to a companion auxiliary crate during the UI-test build.
- Revision annotations allow the same source to validate multiple compiler configurations or feature states.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.
- Feature-gated syntax can change as the feature evolves, making both acceptance and diagnostics unstable.
- Cross-crate setup must keep auxiliary crate names and exported items synchronized with this test source.
- Usefulness tests are sensitive to changes in constructor enumeration, hidden fields, non-exhaustive handling, and inhabitedness reasoning.

## Test/Build Signals
- Visible UI directives: //@ aux-build:empty.rs; //@ revisions: normal exhaustive_patterns.
- Inline diagnostic annotations present: ERROR=6, NOTE=17.
- Representative annotated diagnostics: NOTE `the lint level is defined here`; ERROR `unreachable pattern`; NOTE `matches no values`.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
