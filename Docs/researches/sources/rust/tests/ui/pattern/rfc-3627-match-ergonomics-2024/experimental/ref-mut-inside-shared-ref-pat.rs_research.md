# Research: sources/rust/tests/ui/pattern/rfc-3627-match-ergonomics-2024/experimental/ref-mut-inside-shared-ref-pat.rs

## Purpose
Primary source comment: Tests for `&` patterns matched against `&mut` reference types where the inner pattern attempts. In the broader `pattern` UI-test area, this test covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.
Additional source comments highlight: to bind by mutable reference.

## Important APIs/Data Structures
- Named Rust items in this source: fn `main`, macro_rules! `pat`.
- Important tested constructs: match ergonomics binding modes, macro expansion interaction, RFC 3627 match ergonomics 2024.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `let` statements place the tested syntax directly in pattern or initializer positions, often before later control flow is relevant.
- Loop or conditional constructs exercise pattern grammar in control-flow heads as well as body parsing/recovery.
- Macro invocations or definitions add an expansion boundary where parser and diagnostic behavior must remain stable.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: fn `main`, macro_rules! `pat`.
- Focused constructs in the file include match ergonomics binding modes, macro expansion interaction, RFC 3627 match ergonomics 2024.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.
- Crate or item attributes observed include: `allow(incomplete_features)`, `cfg_attr(any(classic2021, classic2024), feature(ref_pat_eat_one_layer_2024))`, `cfg_attr(any(structural2021, structural2024), feature(ref_pat_eat_one_layer_2024_structural))`.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.
- Edition directives or edition-sensitive syntax connect this test to migration and compatibility behavior.
- Revision annotations allow the same source to validate multiple compiler configurations or feature states.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Feature-gated syntax can change as the feature evolves, making both acceptance and diagnostics unstable.
- Borrow-checking and binding-mode tests can shift when MIR borrowck, match ergonomics, or move analysis changes.

## Test/Build Signals
- Visible UI directives: //@ revisions: stable2021 classic2021 structural2021 classic2024 structural2024; //@[stable2021] edition: 2021; //@[classic2021] edition: 2021; //@[structural2021] edition: 2021; //@[classic2024] edition: 2024; //@[structural2024] edition: 2024; //@[classic2024] run-rustfix; //@[structural2024] run-rustfix.
- No inline `//~` diagnostics are visible; pass/fail intent comes from directives or compile outcome.
- The expected signal is determined by the UI harness defaults and any generated stderr snapshot for this source.
