# Research: sources/rust/tests/ui/pattern/issue-88074-pat-range-type-inference-err.rs

## Purpose
This UI pattern test targets the pattern behavior named `issue-88074-pat-range-type-inference-err.rs` and keeps rustc diagnostics and accept/reject behavior stable. In the broader `pattern` UI-test area, it covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.

## Important APIs/Data Structures
- Named Rust items in this source: trait `Zero`, const `ZERO`, impl `Zero`, fn `foo`, fn `bar`, fn `main`.
- Important tested constructs: slice/rest patterns, range patterns, const patterns or const generics.
- Const items, const generics, or const patterns may force CTFE or structural-match checks after parsing.
- Trait, trait-object, or bound syntax is relevant to parser disambiguation and type checking.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `match` arms force pattern construction, usefulness checking, exhaustiveness/unreachability analysis, and per-arm binding-mode validation.
- Loop or conditional constructs exercise pattern grammar in control-flow heads as well as body parsing/recovery.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: trait `Zero`, const `ZERO`, impl `Zero`, fn `foo`, fn `bar`, fn `main`.
- Focused constructs in the file include slice/rest patterns, range patterns, const patterns or const generics.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.

## Test/Build Signals
- No top-level `//@` directive is visible, so the file relies on default compile-fail UI-test behavior unless inline annotations indicate otherwise.
- Inline diagnostic annotations present: ERROR=2.
- Representative annotated diagnostics: ERROR `only `char` and numeric types are allowed in range patterns`; ERROR `type annotations needed [E0282]`.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
