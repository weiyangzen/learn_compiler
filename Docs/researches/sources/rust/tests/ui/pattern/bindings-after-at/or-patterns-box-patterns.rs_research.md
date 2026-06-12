# Research: sources/rust/tests/ui/pattern/bindings-after-at/or-patterns-box-patterns.rs

## Purpose
Primary source comment: Test bindings-after-at with or-patterns and box-patterns. In the broader `pattern` UI-test area, this test covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.

## Important APIs/Data Structures
- Named Rust items in this source: enum `MatchArm`, enum `Test`, fn `test`, fn `main`.
- Important tested constructs: `@` bindings, box patterns, or-patterns, match ergonomics binding modes, macro expansion interaction.
- Feature-gated surface area: `box_patterns`.
- Enums or variants provide constructors used by pattern matching, exhaustiveness, and constructor/field-count diagnostics.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `match` arms force pattern construction, usefulness checking, exhaustiveness/unreachability analysis, and per-arm binding-mode validation.
- Macro invocations or definitions add an expansion boundary where parser and diagnostic behavior must remain stable.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: enum `MatchArm`, enum `Test`, fn `test`, fn `main`.
- Focused constructs in the file include `@` bindings, box patterns, or-patterns, match ergonomics binding modes, macro expansion interaction.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.
- Unstable feature gates used here: `box_patterns`.
- Crate or item attributes observed include: `derive(Debug, PartialEq)`.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.
- Runtime integration matters because the test is expected to execute, not only type-check.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Feature-gated syntax can change as the feature evolves, making both acceptance and diagnostics unstable.

## Test/Build Signals
- Visible UI directives: //@ run-pass.
- No inline `//~` diagnostics are visible; pass/fail intent comes from directives or compile outcome.
- The `run-pass` signal means the compiled program is expected to build and execute successfully.
