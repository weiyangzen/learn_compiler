# Research: sources/rust/tests/ui/pattern/rfc-3637-guard-patterns/name-resolution.rs

## Purpose
Primary source comment: Test that guard patterns can see bindings already in scope and bindings introduced in their. In the broader `pattern` UI-test area, this test covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.
Additional source comments highlight: subpattern, but no other bindings from the containing pattern. Also make sure bindings.; introduced in guard patterns are visible in fn/arm/loop/etc bodies.

## Important APIs/Data Structures
- Named Rust items in this source: fn `good_fn_item`, fn `bad_fn_item_1`, fn `bad_fn_item_2`, fn `main`, fn `test_shadowing`.
- Important tested constructs: `@` bindings, or-patterns, guard-pattern experiment.
- Feature-gated surface area: `guard_patterns`.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `match` arms force pattern construction, usefulness checking, exhaustiveness/unreachability analysis, and per-arm binding-mode validation.
- `let` statements place the tested syntax directly in pattern or initializer positions, often before later control flow is relevant.
- Loop or conditional constructs exercise pattern grammar in control-flow heads as well as body parsing/recovery.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: fn `good_fn_item`, fn `bad_fn_item_1`, fn `bad_fn_item_2`, fn `main`, fn `test_shadowing`.
- Focused constructs in the file include `@` bindings, or-patterns, guard-pattern experiment.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.
- Unstable feature gates used here: `guard_patterns`.
- Crate or item attributes observed include: `expect(incomplete_features)`.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.
- Feature-gated syntax can change as the feature evolves, making both acceptance and diagnostics unstable.

## Test/Build Signals
- No top-level `//@` directive is visible, so the file relies on default compile-fail UI-test behavior unless inline annotations indicate otherwise.
- Inline diagnostic annotations present: ERROR=20.
- Representative annotated diagnostics: ERROR `cannot find value `x` in this scope`; ERROR `cannot find value `y` in this scope`; ERROR `cannot find value `x` in this scope`.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
