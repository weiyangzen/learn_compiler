# Research: sources/rust/tests/ui/pattern/deref-patterns/implicit-const-deref.rs

## Purpose
Primary source comment: Test that we get an error about structural equality rather than a type error when attempting to. In the broader `pattern` UI-test area, this test covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.
Additional source comments highlight: use const patterns of library pointer types. Currently there aren't any smart pointers that can.; be used in constant patterns, but we still need to make sure we don't implicitly dereference the.; scrutinee and end up with a type error; this would prevent us from reporting that only constants.

## Important APIs/Data Structures
- Named Rust items in this source: const `EMPTY`, fn `main`.
- Important tested constructs: const patterns or const generics, deref-pattern experiment.
- Feature-gated surface area: `deref_patterns`.
- Const items, const generics, or const patterns may force CTFE or structural-match checks after parsing.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `match` arms force pattern construction, usefulness checking, exhaustiveness/unreachability analysis, and per-arm binding-mode validation.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: const `EMPTY`, fn `main`.
- Focused constructs in the file include const patterns or const generics, deref-pattern experiment.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.
- Unstable feature gates used here: `deref_patterns`.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.
- Feature-gated syntax can change as the feature evolves, making both acceptance and diagnostics unstable.
- Borrow-checking and binding-mode tests can shift when MIR borrowck, match ergonomics, or move analysis changes.

## Test/Build Signals
- No top-level `//@` directive is visible, so the file relies on default compile-fail UI-test behavior unless inline annotations indicate otherwise.
- Inline diagnostic annotations present: ERROR=1.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
