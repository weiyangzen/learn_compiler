# Research: sources/rust/tests/ui/pattern/self-ctor-133272.rs

## Purpose
Primary source comment: Regression test for <https://github.com/rust-lang/rust/issues/133272>, where a `ref Self` ctor. In the broader `pattern` UI-test area, this test covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.
Additional source comments highlight: makes it possible to hit a `delayed_bug` that was converted into a `span_bug` in.; <https://github.com/rust-lang/rust/pull/121208>, and hitting this reveals that we did not have.; test coverage for this specific code pattern (heh) previously.

## Important APIs/Data Structures
- Named Rust items in this source: struct `Foo`, impl `Foo`, fn `fun`.
- Important tested constructs: match ergonomics binding modes, macro expansion interaction.
- Struct or tuple-struct definitions supply fields and constructors for destructuring and pattern-shape validation.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `let` statements place the tested syntax directly in pattern or initializer positions, often before later control flow is relevant.
- Macro invocations or definitions add an expansion boundary where parser and diagnostic behavior must remain stable.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: struct `Foo`, impl `Foo`, fn `fun`.
- Focused constructs in the file include match ergonomics binding modes, macro expansion interaction.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.
- Crate or item attributes observed include: `crate_type = "lib"`.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.

## Test/Build Signals
- No top-level `//@` directive is visible, so the file relies on default compile-fail UI-test behavior unless inline annotations indicate otherwise.
- Inline diagnostic annotations present: ERROR=2.
- Representative annotated diagnostics: ERROR `expected identifier, found keyword `Self``; ERROR `cannot find struct, variant or union type `S` in this scope`.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
