# Research: sources/rust/tests/ui/pattern/bindings-after-at/borrowck-pat-ref-mut-and-ref.rs

## Purpose
Primary source comment: Prevent promotion. In the broader `pattern` UI-test area, this test covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.

## Important APIs/Data Structures
- Named Rust items in this source: enum `Option`, fn `main`, struct `U`, fn `u`, fn `f1`, fn `f2`, fn `f3`, fn `f4_also_moved`.
- Important tested constructs: `@` bindings, or-patterns, slice/rest patterns, match ergonomics binding modes, macro expansion interaction.
- Enums or variants provide constructors used by pattern matching, exhaustiveness, and constructor/field-count diagnostics.
- Struct or tuple-struct definitions supply fields and constructors for destructuring and pattern-shape validation.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `match` arms force pattern construction, usefulness checking, exhaustiveness/unreachability analysis, and per-arm binding-mode validation.
- `let` statements place the tested syntax directly in pattern or initializer positions, often before later control flow is relevant.
- Macro invocations or definitions add an expansion boundary where parser and diagnostic behavior must remain stable.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: enum `Option`, fn `main`, struct `U`, fn `u`, fn `f1`, fn `f2`.
- Focused constructs in the file include `@` bindings, or-patterns, slice/rest patterns, match ergonomics binding modes, macro expansion interaction.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.
- Borrow-checking and binding-mode tests can shift when MIR borrowck, match ergonomics, or move analysis changes.

## Test/Build Signals
- No top-level `//@` directive is visible, so the file relies on default compile-fail UI-test behavior unless inline annotations indicate otherwise.
- Inline diagnostic annotations present: ERROR=51.
- Representative annotated diagnostics: ERROR `cannot borrow value as immutable because it is also borrowed as mutable`; ERROR `cannot borrow value as mutable because it is also borrowed as immutable`; ERROR `cannot borrow value as mutable because it is also borrowed as immutable`.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
