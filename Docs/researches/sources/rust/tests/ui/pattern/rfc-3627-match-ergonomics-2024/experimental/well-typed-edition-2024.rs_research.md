# Research: sources/rust/tests/ui/pattern/rfc-3627-match-ergonomics-2024/experimental/well-typed-edition-2024.rs

## Purpose
Primary source comment: Test cases for well-typed patterns in edition 2024. These are in their own file to ensure we. In the broader `pattern` UI-test area, this test covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.
Additional source comments highlight: pass both HIR typeck and MIR borrowck, as we may skip the latter if grouped with failing tests.

## Important APIs/Data Structures
- Named Rust items in this source: fn `main`, fn `borrowck_error_on_structural2021`.
- Important tested constructs: match ergonomics binding modes, RFC 3627 match ergonomics 2024.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `let` statements place the tested syntax directly in pattern or initializer positions, often before later control flow is relevant.
- Loop or conditional constructs exercise pattern grammar in control-flow heads as well as body parsing/recovery.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: fn `main`, fn `borrowck_error_on_structural2021`.
- Focused constructs in the file include match ergonomics binding modes, RFC 3627 match ergonomics 2024.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.
- Crate or item attributes observed include: `allow(incomplete_features, unused_mut)`, `cfg_attr(any(classic2021, classic2024), feature(ref_pat_eat_one_layer_2024))`, `cfg_attr(any(structural2021, structural2024), feature(ref_pat_eat_one_layer_2024_structural))`, `cfg(any(stable2021, classic2021, structural2021))`, `cfg(any(classic2024, structural2024))`, `cfg(any(classic2021, structural2021, classic2024, structural2024))`.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.
- Edition directives or edition-sensitive syntax connect this test to migration and compatibility behavior.
- Revision annotations allow the same source to validate multiple compiler configurations or feature states.
- Runtime integration matters because the test is expected to execute, not only type-check.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Feature-gated syntax can change as the feature evolves, making both acceptance and diagnostics unstable.

## Test/Build Signals
- Visible UI directives: //@ revisions: stable2021 classic2021 structural2021 classic2024 structural2024; //@[stable2021] edition: 2021; //@[classic2021] edition: 2021; //@[structural2021] edition: 2021; //@[classic2024] edition: 2024; //@[structural2024] edition: 2024; //@[classic2024] run-pass; //@[structural2024] run-pass; ... (9 directives total).
- No inline `//~` diagnostics are visible; pass/fail intent comes from directives or compile outcome.
- The `run-pass` signal means the compiled program is expected to build and execute successfully.
