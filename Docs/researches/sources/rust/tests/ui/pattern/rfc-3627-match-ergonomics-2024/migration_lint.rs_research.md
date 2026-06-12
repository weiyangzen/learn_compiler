# Research: sources/rust/tests/ui/pattern/rfc-3627-match-ergonomics-2024/migration_lint.rs

## Purpose
Primary source comment: Tests type equality in a way that avoids coercing `&&T` to `&T`. In the broader `pattern` UI-test area, this test covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.

## Important APIs/Data Structures
- Named Rust items in this source: struct `Foo`, trait `Eq`, fn `assert_type_eq`, fn `main`, struct `Struct`.
- Important tested constructs: `@` bindings, foreign/unsafe syntax, match ergonomics binding modes, macro expansion interaction, RFC 3627 match ergonomics 2024.
- Feature-gated surface area: `mut_ref`.
- Struct or tuple-struct definitions supply fields and constructors for destructuring and pattern-shape validation.
- Trait, trait-object, or bound syntax is relevant to parser disambiguation and type checking.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `match` arms force pattern construction, usefulness checking, exhaustiveness/unreachability analysis, and per-arm binding-mode validation.
- `let` statements place the tested syntax directly in pattern or initializer positions, often before later control flow is relevant.
- Loop or conditional constructs exercise pattern grammar in control-flow heads as well as body parsing/recovery.
- Macro invocations or definitions add an expansion boundary where parser and diagnostic behavior must remain stable.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: struct `Foo`, trait `Eq`, fn `assert_type_eq`, fn `main`, struct `Struct`.
- Focused constructs in the file include `@` bindings, foreign/unsafe syntax, match ergonomics binding modes, macro expansion interaction, RFC 3627 match ergonomics 2024.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.
- Unstable feature gates used here: `mut_ref`.
- Auxiliary crate dependencies declared by the test: `migration_lint_macros.rs`.
- The source imports an external or auxiliary crate with `extern crate`, so name resolution crosses crate boundaries.
- Crate or item attributes observed include: `allow(incomplete_features, unused)`, `deny(rust_2024_incompatible_pat)`.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.
- The `aux-build` directive links this source to a companion auxiliary crate during the UI-test build.
- Edition directives or edition-sensitive syntax connect this test to migration and compatibility behavior.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.
- Feature-gated syntax can change as the feature evolves, making both acceptance and diagnostics unstable.
- Cross-crate setup must keep auxiliary crate names and exported items synchronized with this test source.

## Test/Build Signals
- Visible UI directives: //@ edition: 2021; //@ run-rustfix; //@ rustfix-only-machine-applicable; //@ aux-build:migration_lint_macros.rs.
- Inline diagnostic annotations present: ERROR=34, WARN=32.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
