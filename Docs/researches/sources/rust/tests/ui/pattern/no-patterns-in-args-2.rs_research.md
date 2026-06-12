# Research: sources/rust/tests/ui/pattern/no-patterns-in-args-2.rs

## Purpose
This UI pattern test targets the pattern behavior named `no-patterns-in-args-2.rs` and keeps rustc diagnostics and accept/reject behavior stable. In the broader `pattern` UI-test area, it covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.

## Important APIs/Data Structures
- Named Rust items in this source: trait `Tr`, fn `f1`, fn `f2`, fn `g1`, fn `g2`, fn `g3`, fn `main`.
- Important tested constructs: match ergonomics binding modes.
- Trait, trait-object, or bound syntax is relevant to parser disambiguation and type checking.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: trait `Tr`, fn `f1`, fn `f2`, fn `g1`, fn `g2`, fn `g3`.
- Focused constructs in the file include match ergonomics binding modes.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.
- Crate or item attributes observed include: `deny(patterns_in_fns_without_body)`, `allow(anonymous_parameters)`.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.
- Edition directives or edition-sensitive syntax connect this test to migration and compatibility behavior.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.

## Test/Build Signals
- Visible UI directives: //@ edition:2015.
- Inline diagnostic annotations present: ERROR=2, WARN=1.
- Representative annotated diagnostics: ERROR `patterns aren't allowed in functions without bodies`; WARN `was previously accepted`; ERROR `patterns aren't allowed in functions without bodies`.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
