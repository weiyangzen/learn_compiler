# Research: sources/rust/tests/ui/pattern/mut_preserve_binding_mode_2024.rs

## Purpose
This UI pattern test targets the pattern behavior named `mut_preserve_binding_mode_2024.rs` and keeps rustc diagnostics and accept/reject behavior stable. In the broader `pattern` UI-test area, it covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.

## Important APIs/Data Structures
- Named Rust items in this source: struct `Foo`, fn `main`.
- Important tested constructs: match ergonomics binding modes.
- Feature-gated surface area: `mut_ref`, `ref_pat_eat_one_layer_2024`.
- Struct or tuple-struct definitions supply fields and constructors for destructuring and pattern-shape validation.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `let` statements place the tested syntax directly in pattern or initializer positions, often before later control flow is relevant.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: struct `Foo`, fn `main`.
- Focused constructs in the file include match ergonomics binding modes.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.
- Unstable feature gates used here: `mut_ref`, `ref_pat_eat_one_layer_2024`.
- Crate or item attributes observed include: `allow(incomplete_features, unused)`.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.
- Edition directives or edition-sensitive syntax connect this test to migration and compatibility behavior.
- Runtime integration matters because the test is expected to execute, not only type-check.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Feature-gated syntax can change as the feature evolves, making both acceptance and diagnostics unstable.

## Test/Build Signals
- Visible UI directives: //@ run-pass; //@ edition: 2024.
- No inline `//~` diagnostics are visible; pass/fail intent comes from directives or compile outcome.
- The `run-pass` signal means the compiled program is expected to build and execute successfully.
