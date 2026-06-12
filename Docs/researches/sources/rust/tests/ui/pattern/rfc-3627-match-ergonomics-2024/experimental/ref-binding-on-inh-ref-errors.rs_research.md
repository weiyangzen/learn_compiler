# Research: sources/rust/tests/ui/pattern/rfc-3627-match-ergonomics-2024/experimental/ref-binding-on-inh-ref-errors.rs

## Purpose
Primary source comment: Tests for errors from binding with `ref x` under a by-ref default binding mode in edition 2024. In the broader `pattern` UI-test area, this test covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.
Additional source comments highlight: These can't be in the same body as tests for other errors, since they're emitted during THIR.; construction. The errors on stable edition 2021 Rust are unrelated.; These only fail on the eat-inner variant of the new edition 2024 pattern typing rules.

## Important APIs/Data Structures
- Named Rust items in this source: fn `errors_from_eating_the_real_reference`, fn `errors_from_eating_the_real_reference_caught_in_hir_typeck_on_stable`, fn `errors_dependent_on_eating_order_caught_in_hir_typeck_when_eating_outer`, fn `borrowck_errors_in_old_editions`, fn `main`.
- Important tested constructs: match ergonomics binding modes, RFC 3627 match ergonomics 2024.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `let` statements place the tested syntax directly in pattern or initializer positions, often before later control flow is relevant.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: fn `errors_from_eating_the_real_reference`, fn `errors_from_eating_the_real_reference_caught_in_hir_typeck_on_stable`, fn `errors_dependent_on_eating_order_caught_in_hir_typeck_when_eating_outer`, fn `borrowck_errors_in_old_editions`, fn `main`.
- Focused constructs in the file include match ergonomics binding modes, RFC 3627 match ergonomics 2024.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.
- Crate or item attributes observed include: `allow(incomplete_features)`, `cfg_attr(any(classic2021, classic2024), feature(ref_pat_eat_one_layer_2024))`, `cfg_attr(any(structural2021, structural2024), feature(ref_pat_eat_one_layer_2024_structural))`, `cfg(any(stable2021, classic2021, structural2021))`, `cfg(classic2024)`, `cfg(any(classic2021, structural2021))`.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.
- Edition directives or edition-sensitive syntax connect this test to migration and compatibility behavior.
- Revision annotations allow the same source to validate multiple compiler configurations or feature states.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.
- Feature-gated syntax can change as the feature evolves, making both acceptance and diagnostics unstable.
- Borrow-checking and binding-mode tests can shift when MIR borrowck, match ergonomics, or move analysis changes.

## Test/Build Signals
- Visible UI directives: //@ revisions: stable2021 classic2021 structural2021 classic2024 structural2024; //@[stable2021] edition: 2021; //@[classic2021] edition: 2021; //@[structural2021] edition: 2021; //@[classic2024] edition: 2024; //@[structural2024] edition: 2024; //@ dont-require-annotations: NOTE.
- Inline diagnostic annotations present: ERROR=1.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
