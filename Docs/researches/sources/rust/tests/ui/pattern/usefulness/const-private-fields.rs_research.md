# Research: sources/rust/tests/ui/pattern/usefulness/const-private-fields.rs

## Purpose
Primary source comment: Check that we don't ignore private fields in usefulness checking. In the broader `pattern` UI-test area, this test covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.

## Important APIs/Data Structures
- Named Rust items in this source: mod `inner`, struct `PrivateField`, const `FOO`, const `BAR`, fn `main`.
- Important tested constructs: slice/rest patterns, const patterns or const generics, usefulness/exhaustiveness analysis.
- Const items, const generics, or const patterns may force CTFE or structural-match checks after parsing.
- Struct or tuple-struct definitions supply fields and constructors for destructuring and pattern-shape validation.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `match` arms force pattern construction, usefulness checking, exhaustiveness/unreachability analysis, and per-arm binding-mode validation.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: mod `inner`, struct `PrivateField`, const `FOO`, const `BAR`, fn `main`.
- Focused constructs in the file include slice/rest patterns, const patterns or const generics, usefulness/exhaustiveness analysis.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.
- Crate or item attributes observed include: `deny(unreachable_patterns)`, `derive(PartialEq, Eq)`.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Usefulness tests are sensitive to changes in constructor enumeration, hidden fields, non-exhaustive handling, and inhabitedness reasoning.

## Test/Build Signals
- Visible UI directives: //@ check-pass.
- No inline `//~` diagnostics are visible; pass/fail intent comes from directives or compile outcome.
- The `check-pass` signal means analysis should succeed without requiring code generation.
