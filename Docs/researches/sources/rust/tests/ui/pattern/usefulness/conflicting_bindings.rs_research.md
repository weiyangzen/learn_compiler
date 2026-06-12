# Research: sources/rust/tests/ui/pattern/usefulness/conflicting_bindings.rs

## Purpose
This UI pattern test targets the pattern behavior named `conflicting_bindings.rs` and keeps rustc diagnostics and accept/reject behavior stable. In the broader `pattern` UI-test area, it covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.

## Important APIs/Data Structures
- Named Rust items in this source: fn `main`.
- Important tested constructs: `@` bindings, match ergonomics binding modes, usefulness/exhaustiveness analysis.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `match` arms force pattern construction, usefulness checking, exhaustiveness/unreachability analysis, and per-arm binding-mode validation.
- `let` statements place the tested syntax directly in pattern or initializer positions, often before later control flow is relevant.
- Loop or conditional constructs exercise pattern grammar in control-flow heads as well as body parsing/recovery.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: fn `main`.
- Focused constructs in the file include `@` bindings, match ergonomics binding modes, usefulness/exhaustiveness analysis.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.
- Edition directives or edition-sensitive syntax connect this test to migration and compatibility behavior.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.
- Usefulness tests are sensitive to changes in constructor enumeration, hidden fields, non-exhaustive handling, and inhabitedness reasoning.

## Test/Build Signals
- Visible UI directives: //@ edition: 2024.
- Inline diagnostic annotations present: ERROR=9.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
