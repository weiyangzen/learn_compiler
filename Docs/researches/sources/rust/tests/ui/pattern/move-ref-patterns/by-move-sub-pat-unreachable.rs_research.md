# Research: sources/rust/tests/ui/pattern/move-ref-patterns/by-move-sub-pat-unreachable.rs

## Purpose
Primary source comment: When conflicts between by-move bindings in `by_move_1 @ has_by_move` patterns. In the broader `pattern` UI-test area, this test covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.
Additional source comments highlight: happen and that code is unreachable according to borrowck, we accept this code.; In particular, we want to ensure here that an ICE does not happen, which it did originally.

## Important APIs/Data Structures
- Named Rust items in this source: fn `main`, struct `S`.
- Important tested constructs: `@` bindings.
- Struct or tuple-struct definitions supply fields and constructors for destructuring and pattern-shape validation.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `let` statements place the tested syntax directly in pattern or initializer positions, often before later control flow is relevant.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: fn `main`, struct `S`.
- Focused constructs in the file include `@` bindings.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Borrow-checking and binding-mode tests can shift when MIR borrowck, match ergonomics, or move analysis changes.

## Test/Build Signals
- Visible UI directives: //@ check-pass.
- No inline `//~` diagnostics are visible; pass/fail intent comes from directives or compile outcome.
- The `check-pass` signal means analysis should succeed without requiring code generation.
