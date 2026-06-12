# Research: sources/rust/tests/ui/pattern/rfc-3627-match-ergonomics-2024/experimental/auxiliary/mixed-editions-macros.rs

## Purpose
Primary source comment: This contains macros in an edition *different* to the one used in `../mixed-editions.rs`, in. In the broader `pattern` UI-test area, this test covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.
Additional source comments highlight: order to test typing mixed-edition patterns.

## Important APIs/Data Structures
- Named Rust items in this source: macro_rules! `match_ctor`, macro_rules! `match_ref`, macro_rules! `bind`, macro_rules! `bind_ref`, macro_rules! `bind_mut`, macro_rules! `bind_ref_mut`.
- Important tested constructs: match ergonomics binding modes, macro expansion interaction, cross-crate auxiliary integration, RFC 3627 match ergonomics 2024.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- Macro invocations or definitions add an expansion boundary where parser and diagnostic behavior must remain stable.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: macro_rules! `match_ctor`, macro_rules! `match_ref`, macro_rules! `bind`, macro_rules! `bind_ref`, macro_rules! `bind_mut`, macro_rules! `bind_ref_mut`.
- Focused constructs in the file include match ergonomics binding modes, macro expansion interaction, cross-crate auxiliary integration, RFC 3627 match ergonomics 2024.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.
- This file is itself an auxiliary source and is intended to be compiled for another UI test rather than as a standalone scenario.
- Crate or item attributes observed include: `macro_export`.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.
- Edition directives or edition-sensitive syntax connect this test to migration and compatibility behavior.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.

## Test/Build Signals
- Visible UI directives: //@[classic2021] edition: 2024; //@[structural2021] edition: 2024; //@[classic2024] edition: 2021; //@[structural2024] edition: 2021.
- No inline `//~` diagnostics are visible; pass/fail intent comes from directives or compile outcome.
- The expected signal is determined by the UI harness defaults and any generated stderr snapshot for this source.
