# Research: sources/rust/tests/ui/pattern/deref-patterns/const-pats-do-not-mislead-inference.rs

## Purpose
Primary source comment: `deref_patterns` allows string and byte string literal patterns to implicitly peel references. In the broader `pattern` UI-test area, this test covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.
Additional source comments highlight: and smart pointers from the scrutinee before matching. Since strings and byte strings themselves.; have reference types, we need to make sure we don't peel too much. By leaving the type of the.; match scrutinee partially uninferred, these tests make sure we only peel as much as needed in.

## Important APIs/Data Structures
- Named Rust items in this source: fn `uninferred`, trait `Is`, fn `has_type`, impl `Is`, fn `main`.
- Important tested constructs: slice/rest patterns, range patterns, match ergonomics binding modes, macro expansion interaction, deref-pattern experiment.
- Trait, trait-object, or bound syntax is relevant to parser disambiguation and type checking.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `let` statements place the tested syntax directly in pattern or initializer positions, often before later control flow is relevant.
- Loop or conditional constructs exercise pattern grammar in control-flow heads as well as body parsing/recovery.
- Macro invocations or definitions add an expansion boundary where parser and diagnostic behavior must remain stable.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: fn `uninferred`, trait `Is`, fn `has_type`, impl `Is`, fn `main`.
- Focused constructs in the file include slice/rest patterns, range patterns, match ergonomics binding modes, macro expansion interaction, deref-pattern experiment.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.
- Crate or item attributes observed include: `cfg_attr(deref_patterns, feature(deref_patterns))`.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.
- Revision annotations allow the same source to validate multiple compiler configurations or feature states.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Feature-gated syntax can change as the feature evolves, making both acceptance and diagnostics unstable.
- Borrow-checking and binding-mode tests can shift when MIR borrowck, match ergonomics, or move analysis changes.

## Test/Build Signals
- Visible UI directives: //@ revisions: stable deref_patterns; //@[deref_patterns] check-pass.
- No inline `//~` diagnostics are visible; pass/fail intent comes from directives or compile outcome.
- The `check-pass` signal means analysis should succeed without requiring code generation.
