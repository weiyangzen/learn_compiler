# Research: sources/rust/tests/ui/pattern/bindings-after-at/borrowck-pat-by-copy-bindings-in-at.rs

## Purpose
Primary source comment: Test `Copy` bindings in the rhs of `@` patterns. In the broader `pattern` UI-test area, this test covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.

## Important APIs/Data Structures
- Named Rust items in this source: struct `C`, fn `mk_c`, struct `P`, enum `E`, fn `main`, fn `foo`.
- Important tested constructs: `@` bindings, or-patterns, slice/rest patterns, match ergonomics binding modes.
- Enums or variants provide constructors used by pattern matching, exhaustiveness, and constructor/field-count diagnostics.
- Struct or tuple-struct definitions supply fields and constructors for destructuring and pattern-shape validation.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `match` arms force pattern construction, usefulness checking, exhaustiveness/unreachability analysis, and per-arm binding-mode validation.
- `let` statements place the tested syntax directly in pattern or initializer positions, often before later control flow is relevant.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: struct `C`, fn `mk_c`, struct `P`, enum `E`, fn `main`, fn `foo`.
- Focused constructs in the file include `@` bindings, or-patterns, slice/rest patterns, match ergonomics binding modes.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.
- Crate or item attributes observed include: `allow(dropping_copy_types)`, `derive(Copy, Clone)`.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Borrow-checking and binding-mode tests can shift when MIR borrowck, match ergonomics, or move analysis changes.

## Test/Build Signals
- Visible UI directives: //@ check-pass.
- No inline `//~` diagnostics are visible; pass/fail intent comes from directives or compile outcome.
- The `check-pass` signal means analysis should succeed without requiring code generation.
