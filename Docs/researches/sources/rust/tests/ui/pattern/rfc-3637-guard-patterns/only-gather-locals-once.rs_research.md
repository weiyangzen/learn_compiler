# Research: sources/rust/tests/ui/pattern/rfc-3637-guard-patterns/only-gather-locals-once.rs

## Purpose
Primary source comment: Test that `GatherLocalsVisitor` only visits expressions in guard patterns when checking the. In the broader `pattern` UI-test area, this test covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.
Additional source comments highlight: expressions, and not a second time when visiting the pattern. If locals are declared inside the.; the guard expression, it would ICE if visited twice ("evaluated expression more than once").

## Important APIs/Data Structures
- Named Rust items in this source: fn `main`.
- Important tested constructs: guard-pattern experiment.
- Feature-gated surface area: `guard_patterns`.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `match` arms force pattern construction, usefulness checking, exhaustiveness/unreachability analysis, and per-arm binding-mode validation.
- `let` statements place the tested syntax directly in pattern or initializer positions, often before later control flow is relevant.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: fn `main`.
- Focused constructs in the file include guard-pattern experiment.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.
- Unstable feature gates used here: `guard_patterns`.
- Crate or item attributes observed include: `expect(incomplete_features)`.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Feature-gated syntax can change as the feature evolves, making both acceptance and diagnostics unstable.

## Test/Build Signals
- Visible UI directives: //@ check-pass.
- No inline `//~` diagnostics are visible; pass/fail intent comes from directives or compile outcome.
- The `check-pass` signal means analysis should succeed without requiring code generation.
