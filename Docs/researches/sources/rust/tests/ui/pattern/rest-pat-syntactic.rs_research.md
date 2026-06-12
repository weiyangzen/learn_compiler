# Research: sources/rust/tests/ui/pattern/rest-pat-syntactic.rs

## Purpose
Primary source comment: Here we test that `..` is allowed in all pattern locations *syntactically*. In the broader `pattern` UI-test area, this test covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.
Additional source comments highlight: The semantic test is in `rest-pat-semantic-disallowed.rs`.

## Important APIs/Data Structures
- Named Rust items in this source: fn `main`, macro_rules! `accept_pat`, fn `rest_patterns`, fn `foo`.
- Important tested constructs: `@` bindings, box patterns, or-patterns, slice/rest patterns, match ergonomics binding modes, macro expansion interaction.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `match` arms force pattern construction, usefulness checking, exhaustiveness/unreachability analysis, and per-arm binding-mode validation.
- `let` statements place the tested syntax directly in pattern or initializer positions, often before later control flow is relevant.
- Macro invocations or definitions add an expansion boundary where parser and diagnostic behavior must remain stable.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: fn `main`, macro_rules! `accept_pat`, fn `rest_patterns`, fn `foo`.
- Focused constructs in the file include `@` bindings, box patterns, or-patterns, slice/rest patterns, match ergonomics binding modes, macro expansion interaction.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.
- Crate or item attributes observed include: `cfg(false)`.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.

## Test/Build Signals
- Visible UI directives: //@ check-pass.
- Inline diagnostic annotations present: WARN=4.
- Representative annotated diagnostics: WARN `box pattern syntax is experimental`; WARN `unstable syntax`; WARN `box pattern syntax is experimental`.
- The `check-pass` signal means analysis should succeed without requiring code generation.
