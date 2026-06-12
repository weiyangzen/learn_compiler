# Research: sources/rust/tests/ui/pattern/bindings-after-at/nested-type-ascription-syntactically-invalid.rs

## Purpose
Primary source comment: Here we check that type ascription is syntactically invalid when. In the broader `pattern` UI-test area, this test covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.
Additional source comments highlight: not in the top position of an ascribing `let` binding or function parameter.; This has no effect.; We include it to demonstrate that this is the case.

## Important APIs/Data Structures
- Named Rust items in this source: fn `main`, fn `_ok`, fn `_f`, fn `case_1`, fn `case_2`, fn `case_3`.
- Important tested constructs: `@` bindings.
- Feature-gated surface area: `type_ascription`.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `let` statements place the tested syntax directly in pattern or initializer positions, often before later control flow is relevant.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: fn `main`, fn `_ok`, fn `_f`, fn `case_1`, fn `case_2`, fn `case_3`.
- Focused constructs in the file include `@` bindings.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.
- Unstable feature gates used here: `type_ascription`.
- Crate or item attributes observed include: `cfg(false)`.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.
- Feature-gated syntax can change as the feature evolves, making both acceptance and diagnostics unstable.

## Test/Build Signals
- No top-level `//@` directive is visible, so the file relies on default compile-fail UI-test behavior unless inline annotations indicate otherwise.
- Inline diagnostic annotations present: ERROR=3.
- Representative annotated diagnostics: ERROR `expected one of `!``; ERROR `expected one of `)``; ERROR `expected one of `!``.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
