# Research: sources/rust/tests/ui/pattern/rfc-3627-match-ergonomics-2024/experimental/mixed-editions.rs

## Purpose
Primary source comment: Tests for typing mixed-edition patterns under the `ref_pat_eat_one_layer_2024` and. In the broader `pattern` UI-test area, this test covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.
Additional source comments highlight: `ref_pat_eat_one_layer_2024_structural` feature gates.; This is meant both to check that patterns are typed with edition-appropriate typing rules and.; that we keep our internal state consistent when mixing editions.

## Important APIs/Data Structures
- Named Rust items in this source: trait `Eq`, fn `assert_type_eq`, fn `ref_binding_tests`, fn `mut_binding_tests`, fn `layers_eaten_tests`, fn `rule_3_tests`, fn `rules_3_and_5_tests`, fn `rule_4_tests`, fn `rule_5_tests`, fn `rule_5_mutability_error_tests`.
- Important tested constructs: foreign/unsafe syntax, match ergonomics binding modes, macro expansion interaction, RFC 3627 match ergonomics 2024.
- Trait, trait-object, or bound syntax is relevant to parser disambiguation and type checking.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `let` statements place the tested syntax directly in pattern or initializer positions, often before later control flow is relevant.
- Loop or conditional constructs exercise pattern grammar in control-flow heads as well as body parsing/recovery.
- Macro invocations or definitions add an expansion boundary where parser and diagnostic behavior must remain stable.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: trait `Eq`, fn `assert_type_eq`, fn `ref_binding_tests`, fn `mut_binding_tests`, fn `layers_eaten_tests`, fn `rule_3_tests`.
- Focused constructs in the file include foreign/unsafe syntax, match ergonomics binding modes, macro expansion interaction, RFC 3627 match ergonomics 2024.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.
- Auxiliary crate dependencies declared by the test: `mixed-editions-macros.rs`.
- The source imports an external or auxiliary crate with `extern crate`, so name resolution crosses crate boundaries.
- Crate or item attributes observed include: `allow(incomplete_features, unused)`, `cfg_attr(any(classic2021, classic2024), feature(ref_pat_eat_one_layer_2024))`, `cfg_attr(any(structural2021, structural2024), feature(ref_pat_eat_one_layer_2024_structural))`, `cfg(any(classic2021, structural2021))`, `cfg(any(classic2024, structural2024))`, `cfg(any(structural2021, structural2024))`.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.
- The `aux-build` directive links this source to a companion auxiliary crate during the UI-test build.
- Edition directives or edition-sensitive syntax connect this test to migration and compatibility behavior.
- Revision annotations allow the same source to validate multiple compiler configurations or feature states.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.
- Feature-gated syntax can change as the feature evolves, making both acceptance and diagnostics unstable.
- Cross-crate setup must keep auxiliary crate names and exported items synchronized with this test source.

## Test/Build Signals
- Visible UI directives: //@ revisions: classic2021 structural2021 classic2024 structural2024; //@[classic2021] edition: 2021; //@[structural2021] edition: 2021; //@[classic2024] edition: 2024; //@[structural2024] edition: 2024; //@ aux-build:mixed-editions-macros.rs.
- Inline diagnostic annotations present: ERROR=4.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
