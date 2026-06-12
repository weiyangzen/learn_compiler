# Research: sources/rust/tests/ui/pattern/type_mismatch.rs

## Purpose
Primary source comment: These tests used to ICE: rust-lang/rust#109812, rust-lang/rust#150507. In the broader `pattern` UI-test area, this test covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.
Additional source comments highlight: Instead of actually analyzing the erroneous patterns,.; we instead stop after typeck where errors are already.; reported.

## Important APIs/Data Structures
- Named Rust items in this source: enum `Either`, struct `X`, struct `Y`, struct `Z`, const `i32`, impl `Send`, enum `Meow`, fn `consume_fnmut`, impl `FnMut`, fn `move_into_fnmut`.
- Important tested constructs: `@` bindings, or-patterns, const patterns or const generics, match ergonomics binding modes.
- Const items, const generics, or const patterns may force CTFE or structural-match checks after parsing.
- Enums or variants provide constructors used by pattern matching, exhaustiveness, and constructor/field-count diagnostics.
- Struct or tuple-struct definitions supply fields and constructors for destructuring and pattern-shape validation.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `match` arms force pattern construction, usefulness checking, exhaustiveness/unreachability analysis, and per-arm binding-mode validation.
- `let` statements place the tested syntax directly in pattern or initializer positions, often before later control flow is relevant.
- Loop or conditional constructs exercise pattern grammar in control-flow heads as well as body parsing/recovery.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: enum `Either`, struct `X`, struct `Y`, struct `Z`, const `i32`, impl `Send`.
- Focused constructs in the file include `@` bindings, or-patterns, const patterns or const generics, match ergonomics binding modes.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.
- Crate or item attributes observed include: `warn(rust_2021_incompatible_closure_captures)`.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.

## Test/Build Signals
- No top-level `//@` directive is visible, so the file relies on default compile-fail UI-test behavior unless inline annotations indicate otherwise.
- Inline diagnostic annotations present: ERROR=7.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
