# Research: sources/rust/tests/ui/pattern/bindings-after-at/bind-by-copy.rs

## Purpose
Primary source comment: Test copy. In the broader `pattern` UI-test area, this test covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.

## Important APIs/Data Structures
- Named Rust items in this source: struct `A`, struct `B`, struct `D`, struct `C`, enum `E`, fn `main`.
- Important tested constructs: `@` bindings, slice/rest patterns, match ergonomics binding modes, macro expansion interaction.
- Enums or variants provide constructors used by pattern matching, exhaustiveness, and constructor/field-count diagnostics.
- Struct or tuple-struct definitions supply fields and constructors for destructuring and pattern-shape validation.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `match` arms force pattern construction, usefulness checking, exhaustiveness/unreachability analysis, and per-arm binding-mode validation.
- `let` statements place the tested syntax directly in pattern or initializer positions, often before later control flow is relevant.
- Loop or conditional constructs exercise pattern grammar in control-flow heads as well as body parsing/recovery.
- Macro invocations or definitions add an expansion boundary where parser and diagnostic behavior must remain stable.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: struct `A`, struct `B`, struct `D`, struct `C`, enum `E`, fn `main`.
- Focused constructs in the file include `@` bindings, slice/rest patterns, match ergonomics binding modes, macro expansion interaction.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.
- Crate or item attributes observed include: `allow(unused)`, `warn(unused_assignments)`, `derive(Copy, Clone)`, `rustfmt::skip`.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.
- Runtime integration matters because the test is expected to execute, not only type-check.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.

## Test/Build Signals
- Visible UI directives: //@ run-pass.
- Inline diagnostic annotations present: WARN=3.
- Representative annotated diagnostics: WARN `value assigned to `x` is never read`; WARN `value assigned to `y` is never read`; WARN `value assigned to `x` is never read`.
- The `run-pass` signal means the compiled program is expected to build and execute successfully.
