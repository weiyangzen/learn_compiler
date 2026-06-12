# Research: sources/rust/tests/ui/pattern/bindings-after-at/bind-by-move-neither-can-live-while-the-other-survives-1.rs

## Purpose
Primary source comment: This test is taken directly from #16053. In the broader `pattern` UI-test area, this test covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.
Additional source comments highlight: It checks that you cannot use an AND-pattern (`binding @ pat`).; where one side is by-ref and the other is by-move.

## Important APIs/Data Structures
- Named Rust items in this source: struct `X`, fn `main`.
- Important tested constructs: `@` bindings, match ergonomics binding modes, macro expansion interaction.
- Struct or tuple-struct definitions supply fields and constructors for destructuring and pattern-shape validation.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `match` arms force pattern construction, usefulness checking, exhaustiveness/unreachability analysis, and per-arm binding-mode validation.
- `let` statements place the tested syntax directly in pattern or initializer positions, often before later control flow is relevant.
- Macro invocations or definitions add an expansion boundary where parser and diagnostic behavior must remain stable.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: struct `X`, fn `main`.
- Focused constructs in the file include `@` bindings, match ergonomics binding modes, macro expansion interaction.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.
- Borrow-checking and binding-mode tests can shift when MIR borrowck, match ergonomics, or move analysis changes.

## Test/Build Signals
- No top-level `//@` directive is visible, so the file relies on default compile-fail UI-test behavior unless inline annotations indicate otherwise.
- Inline diagnostic annotations present: ERROR=6.
- Representative annotated diagnostics: ERROR `cannot move out of value because it is borrowed`; ERROR `borrow of moved value`; ERROR `borrow of moved value`.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
