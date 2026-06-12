# Research: sources/rust/tests/ui/pattern/bindings-after-at/default-binding-modes-both-sides-independent.rs

## Purpose
Primary source comment: Ensures the independence of each side in `binding @ subpat`. In the broader `pattern` UI-test area, this test covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.
Additional source comments highlight: determine their binding modes independently of each other.; That is, `binding` does not influence `subpat`.; This is important because we might want to allow `p1 @ p2`,.

## Important APIs/Data Structures
- Named Rust items in this source: fn `main`, struct `NotCopy`, fn `f1`, fn `f2`.
- Important tested constructs: `@` bindings, or-patterns, match ergonomics binding modes.
- Struct or tuple-struct definitions supply fields and constructors for destructuring and pattern-shape validation.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `match` arms force pattern construction, usefulness checking, exhaustiveness/unreachability analysis, and per-arm binding-mode validation.
- `let` statements place the tested syntax directly in pattern or initializer positions, often before later control flow is relevant.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: fn `main`, struct `NotCopy`, fn `f1`, fn `f2`.
- Focused constructs in the file include `@` bindings, or-patterns, match ergonomics binding modes.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.

## Test/Build Signals
- No top-level `//@` directive is visible, so the file relies on default compile-fail UI-test behavior unless inline annotations indicate otherwise.
- Inline diagnostic annotations present: ERROR=6.
- Representative annotated diagnostics: ERROR `cannot move out of value because it is borrowed`; ERROR `cannot move out of value because it is borrowed`; ERROR `borrow of moved value`.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
