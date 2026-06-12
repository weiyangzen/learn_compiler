# Research: sources/rust/tests/ui/pattern/usefulness/empty-match.rs

## Purpose
Primary source comment: This tests a match with no arms on various types. In the broader `pattern` UI-test area, this test covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.

## Important APIs/Data Structures
- Named Rust items in this source: fn `nonempty`, const `N`, macro_rules! `match_no_arms`, macro_rules! `match_guarded_arm`, struct `NonEmptyStruct1`, struct `NonEmptyStruct2`, enum `NonEmptyEnum1`, enum `NonEmptyEnum2`, enum `NonEmptyEnum5`, fn `main`.
- Important tested constructs: const patterns or const generics, macro expansion interaction, usefulness/exhaustiveness analysis.
- Feature-gated surface area: `never_type`.
- Const items, const generics, or const patterns may force CTFE or structural-match checks after parsing.
- Enums or variants provide constructors used by pattern matching, exhaustiveness, and constructor/field-count diagnostics.
- Struct or tuple-struct definitions supply fields and constructors for destructuring and pattern-shape validation.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `match` arms force pattern construction, usefulness checking, exhaustiveness/unreachability analysis, and per-arm binding-mode validation.
- `let` statements place the tested syntax directly in pattern or initializer positions, often before later control flow is relevant.
- Macro invocations or definitions add an expansion boundary where parser and diagnostic behavior must remain stable.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: fn `nonempty`, const `N`, macro_rules! `match_no_arms`, macro_rules! `match_guarded_arm`, struct `NonEmptyStruct1`, struct `NonEmptyStruct2`.
- Focused constructs in the file include const patterns or const generics, macro expansion interaction, usefulness/exhaustiveness analysis.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.
- Unstable feature gates used here: `never_type`.
- Crate or item attributes observed include: `cfg_attr(exhaustive_patterns, feature(exhaustive_patterns))`, `deny(unreachable_patterns)`.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.
- Revision annotations allow the same source to validate multiple compiler configurations or feature states.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.
- Feature-gated syntax can change as the feature evolves, making both acceptance and diagnostics unstable.
- Usefulness tests are sensitive to changes in constructor enumeration, hidden fields, non-exhaustive handling, and inhabitedness reasoning.

## Test/Build Signals
- Visible UI directives: //@ revisions: normal exhaustive_patterns.
- Inline diagnostic annotations present: ERROR=26.
- Representative annotated diagnostics: ERROR `type `u8` is non-empty`; ERROR `type `i8` is non-empty`; ERROR `type `usize` is non-empty`.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
