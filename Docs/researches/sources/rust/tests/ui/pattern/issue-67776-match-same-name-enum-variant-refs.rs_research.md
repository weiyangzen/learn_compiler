# Research: sources/rust/tests/ui/pattern/issue-67776-match-same-name-enum-variant-refs.rs

## Purpose
Primary source comment: Test for issue #67776: binding named the same as enum variant. In the broader `pattern` UI-test area, this test covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.
Additional source comments highlight: should report an error even when matching against a reference type.

## Important APIs/Data Structures
- Named Rust items in this source: enum `Foo`, fn `fn1`, fn `fn2`, fn `fn3`, fn `main`.
- Important tested constructs: match ergonomics binding modes.
- Enums or variants provide constructors used by pattern matching, exhaustiveness, and constructor/field-count diagnostics.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `match` arms force pattern construction, usefulness checking, exhaustiveness/unreachability analysis, and per-arm binding-mode validation.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: enum `Foo`, fn `fn1`, fn `fn2`, fn `fn3`, fn `main`.
- Focused constructs in the file include match ergonomics binding modes.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.
- Crate or item attributes observed include: `allow(unused_variables)`, `allow(non_snake_case)`.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.
- Borrow-checking and binding-mode tests can shift when MIR borrowck, match ergonomics, or move analysis changes.

## Test/Build Signals
- No top-level `//@` directive is visible, so the file relies on default compile-fail UI-test behavior unless inline annotations indicate otherwise.
- Inline diagnostic annotations present: ERROR=6.
- Representative annotated diagnostics: ERROR `named the same as one of the variants of the type `Foo``; ERROR `named the same as one of the variants of the type `Foo``; ERROR `named the same as one of the variants of the type `Foo``.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
