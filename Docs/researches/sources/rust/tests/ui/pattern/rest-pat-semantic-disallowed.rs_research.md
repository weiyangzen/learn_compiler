# Research: sources/rust/tests/ui/pattern/rest-pat-semantic-disallowed.rs

## Purpose
Primary source comment: Here we test that rest patterns, i.e. `..`, are not allowed. In the broader `pattern` UI-test area, this test covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.
Additional source comments highlight: outside of slice (+ ident patterns within those), tuple,.; and tuple struct patterns and that duplicates are caught in these contexts.

## Important APIs/Data Structures
- Named Rust items in this source: fn `main`, macro_rules! `mk_pat`, fn `rest_patterns`, fn `foo`, struct `A`.
- Important tested constructs: `@` bindings, box patterns, or-patterns, slice/rest patterns, match ergonomics binding modes, macro expansion interaction.
- Feature-gated surface area: `box_patterns`.
- Struct or tuple-struct definitions supply fields and constructors for destructuring and pattern-shape validation.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `match` arms force pattern construction, usefulness checking, exhaustiveness/unreachability analysis, and per-arm binding-mode validation.
- `let` statements place the tested syntax directly in pattern or initializer positions, often before later control flow is relevant.
- Macro invocations or definitions add an expansion boundary where parser and diagnostic behavior must remain stable.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: fn `main`, macro_rules! `mk_pat`, fn `rest_patterns`, fn `foo`, struct `A`.
- Focused constructs in the file include `@` bindings, box patterns, or-patterns, slice/rest patterns, match ergonomics binding modes, macro expansion interaction.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.
- Unstable feature gates used here: `box_patterns`.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.
- Feature-gated syntax can change as the feature evolves, making both acceptance and diagnostics unstable.

## Test/Build Signals
- No top-level `//@` directive is visible, so the file relies on default compile-fail UI-test behavior unless inline annotations indicate otherwise.
- Inline diagnostic annotations present: ERROR=23.
- Representative annotated diagnostics: ERROR ``..` patterns are not allowed here`; ERROR ``..` patterns are not allowed here`; ERROR ``..` patterns are not allowed here`.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
