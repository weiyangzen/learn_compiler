# Research: sources/rust/tests/ui/pattern/non-structural-match-types.rs

## Purpose
This UI pattern test targets the pattern behavior named `non-structural-match-types.rs` and keeps rustc diagnostics and accept/reject behavior stable. In the broader `pattern` UI-test area, it covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.

## Important APIs/Data Structures
- Named Rust items in this source: struct `AnyOption`, const `NONE`, fn `uwu`, fn `defines`, fn `main`.
- Important tested constructs: or-patterns, const patterns or const generics.
- Const items, const generics, or const patterns may force CTFE or structural-match checks after parsing.
- Struct or tuple-struct definitions supply fields and constructors for destructuring and pattern-shape validation.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `match` arms force pattern construction, usefulness checking, exhaustiveness/unreachability analysis, and per-arm binding-mode validation.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: struct `AnyOption`, const `NONE`, fn `uwu`, fn `defines`, fn `main`.
- Focused constructs in the file include or-patterns, const patterns or const generics.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.
- Edition directives or edition-sensitive syntax connect this test to migration and compatibility behavior.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.

## Test/Build Signals
- Visible UI directives: //@ edition:2021.
- Inline diagnostic annotations present: ERROR=2.
- Representative annotated diagnostics: ERROR `constant of non-structural type`; ERROR `constant of non-structural type`.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
