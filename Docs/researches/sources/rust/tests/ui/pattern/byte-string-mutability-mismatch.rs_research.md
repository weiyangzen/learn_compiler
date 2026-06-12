# Research: sources/rust/tests/ui/pattern/byte-string-mutability-mismatch.rs

## Purpose
Primary source comment: Byte string literal patterns use the mutability of the literal, rather than the mutability of. In the broader `pattern` UI-test area, this test covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.
Additional source comments highlight: the pattern's scrutinee. Since byte string literals are always shared references, it's a.; mismatch to use a byte string literal pattern to match on a mutable array or slice reference.

## Important APIs/Data Structures
- Named Rust items in this source: fn `main`.
- Important tested constructs: slice/rest patterns, match ergonomics binding modes.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `match` arms force pattern construction, usefulness checking, exhaustiveness/unreachability analysis, and per-arm binding-mode validation.
- `let` statements place the tested syntax directly in pattern or initializer positions, often before later control flow is relevant.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: fn `main`.
- Focused constructs in the file include slice/rest patterns, match ergonomics binding modes.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.

## Test/Build Signals
- Visible UI directives: //@ dont-require-annotations: NOTE.
- Inline diagnostic annotations present: ERROR=2, NOTE=2.
- Representative annotated diagnostics: ERROR `mismatched types`; NOTE `types differ in mutability`; ERROR `mismatched types`.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
