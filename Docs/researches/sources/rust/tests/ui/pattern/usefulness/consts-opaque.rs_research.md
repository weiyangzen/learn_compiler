# Research: sources/rust/tests/ui/pattern/usefulness/consts-opaque.rs

## Purpose
Primary source comment: This file tests the exhaustiveness algorithm on opaque constants. Most of the examples give. In the broader `pattern` UI-test area, this test covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.
Additional source comments highlight: unnecessary warnings because const_to_pat.rs converts a constant pattern to a wildcard when the.; constant is not allowed as a pattern. This is an edge case so we may not care to fix it.; See also https://github.com/rust-lang/rust/issues/78057.

## Important APIs/Data Structures
- Named Rust items in this source: struct `Foo`, impl `Eq`, const `FOO`, const `FOO_REF`, const `FOO_REF_REF`, struct `Bar`, const `BAR`, enum `Baz`, const `BAZ`, fn `main`.
- Important tested constructs: const patterns or const generics, usefulness/exhaustiveness analysis.
- Const items, const generics, or const patterns may force CTFE or structural-match checks after parsing.
- Enums or variants provide constructors used by pattern matching, exhaustiveness, and constructor/field-count diagnostics.
- Struct or tuple-struct definitions supply fields and constructors for destructuring and pattern-shape validation.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `match` arms force pattern construction, usefulness checking, exhaustiveness/unreachability analysis, and per-arm binding-mode validation.
- Loop or conditional constructs exercise pattern grammar in control-flow heads as well as body parsing/recovery.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: struct `Foo`, impl `Eq`, const `FOO`, const `FOO_REF`, const `FOO_REF_REF`, struct `Bar`.
- Focused constructs in the file include const patterns or const generics, usefulness/exhaustiveness analysis.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.
- Crate or item attributes observed include: `deny(unreachable_patterns)`, `derive(PartialEq)`, `rustfmt::skip`, `derive(PartialEq, Eq)`.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.
- Usefulness tests are sensitive to changes in constructor enumeration, hidden fields, non-exhaustive handling, and inhabitedness reasoning.

## Test/Build Signals
- No top-level `//@` directive is visible, so the file relies on default compile-fail UI-test behavior unless inline annotations indicate otherwise.
- Inline diagnostic annotations present: ERROR=17.
- Representative annotated diagnostics: ERROR `unreachable pattern`; ERROR `unreachable pattern`; ERROR `unreachable pattern`.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
