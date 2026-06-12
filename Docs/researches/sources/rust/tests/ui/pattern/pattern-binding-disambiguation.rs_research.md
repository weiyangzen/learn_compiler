# Research: sources/rust/tests/ui/pattern/pattern-binding-disambiguation.rs

## Purpose
This UI pattern test targets the pattern behavior named `pattern-binding-disambiguation.rs` and keeps rustc diagnostics and accept/reject behavior stable. In the broader `pattern` UI-test area, it covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.

## Important APIs/Data Structures
- Named Rust items in this source: struct `UnitStruct`, struct `TupleStruct`, struct `BracedStruct`, enum `E`, const `CONST`, static `STATIC`, fn `function`, fn `main`.
- Important tested constructs: const patterns or const generics.
- Const items, const generics, or const patterns may force CTFE or structural-match checks after parsing.
- Enums or variants provide constructors used by pattern matching, exhaustiveness, and constructor/field-count diagnostics.
- Struct or tuple-struct definitions supply fields and constructors for destructuring and pattern-shape validation.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `match` arms force pattern construction, usefulness checking, exhaustiveness/unreachability analysis, and per-arm binding-mode validation.
- `let` statements place the tested syntax directly in pattern or initializer positions, often before later control flow is relevant.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: struct `UnitStruct`, struct `TupleStruct`, struct `BracedStruct`, enum `E`, const `CONST`, static `STATIC`.
- Focused constructs in the file include const patterns or const generics.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.

## Test/Build Signals
- No top-level `//@` directive is visible, so the file relies on default compile-fail UI-test behavior unless inline annotations indicate otherwise.
- Inline diagnostic annotations present: ERROR=8.
- Representative annotated diagnostics: ERROR `match bindings cannot shadow tuple structs`; ERROR `match bindings cannot shadow tuple variants`; ERROR `match bindings cannot shadow statics`.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
