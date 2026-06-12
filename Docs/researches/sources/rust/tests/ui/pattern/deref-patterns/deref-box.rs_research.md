# Research: sources/rust/tests/ui/pattern/deref-patterns/deref-box.rs

## Purpose
Primary source comment: Deref patterns on boxes are lowered using built-in derefs, rather than generic `Deref::deref`. In the broader `pattern` UI-test area, this test covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.
Additional source comments highlight: and `DerefMut::deref_mut`. Test that they work as expected.

## Important APIs/Data Structures
- Named Rust items in this source: fn `unbox_1`, fn `unbox_2`, fn `unbox_separately`, fn `main`.
- Important tested constructs: match ergonomics binding modes, macro expansion interaction, deref-pattern experiment.
- Feature-gated surface area: `deref_patterns`.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `let` statements place the tested syntax directly in pattern or initializer positions, often before later control flow is relevant.
- Macro invocations or definitions add an expansion boundary where parser and diagnostic behavior must remain stable.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: fn `unbox_1`, fn `unbox_2`, fn `unbox_separately`, fn `main`.
- Focused constructs in the file include match ergonomics binding modes, macro expansion interaction, deref-pattern experiment.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.
- Unstable feature gates used here: `deref_patterns`.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.
- Runtime integration matters because the test is expected to execute, not only type-check.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Feature-gated syntax can change as the feature evolves, making both acceptance and diagnostics unstable.
- Borrow-checking and binding-mode tests can shift when MIR borrowck, match ergonomics, or move analysis changes.

## Test/Build Signals
- Visible UI directives: //@ run-pass.
- No inline `//~` diagnostics are visible; pass/fail intent comes from directives or compile outcome.
- The `run-pass` signal means the compiled program is expected to build and execute successfully.
