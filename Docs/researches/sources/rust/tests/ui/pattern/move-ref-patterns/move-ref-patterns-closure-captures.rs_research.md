# Research: sources/rust/tests/ui/pattern/move-ref-patterns/move-ref-patterns-closure-captures.rs

## Purpose
This UI pattern test targets the pattern behavior named `move-ref-patterns-closure-captures.rs` and keeps rustc diagnostics and accept/reject behavior stable. In the broader `pattern` UI-test area, it covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.

## Important APIs/Data Structures
- Named Rust items in this source: fn `main`, struct `U`, fn `accept_fn_once`, impl `FnOnce`, fn `accept_fn_mut`, impl `FnMut`, fn `accept_fn`, impl `Fn`.
- Important tested constructs: or-patterns, match ergonomics binding modes.
- Struct or tuple-struct definitions supply fields and constructors for destructuring and pattern-shape validation.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `let` statements place the tested syntax directly in pattern or initializer positions, often before later control flow is relevant.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: fn `main`, struct `U`, fn `accept_fn_once`, impl `FnOnce`, fn `accept_fn_mut`, impl `FnMut`.
- Focused constructs in the file include or-patterns, match ergonomics binding modes.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.
- Edition directives or edition-sensitive syntax connect this test to migration and compatibility behavior.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.
- Borrow-checking and binding-mode tests can shift when MIR borrowck, match ergonomics, or move analysis changes.

## Test/Build Signals
- Visible UI directives: //@ edition:2015..2021.
- Inline diagnostic annotations present: ERROR=3.
- Representative annotated diagnostics: ERROR `expected a closure that implements the `FnMut``; ERROR `expected a closure that implements the `Fn``; ERROR `expected a closure that implements the `Fn``.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
