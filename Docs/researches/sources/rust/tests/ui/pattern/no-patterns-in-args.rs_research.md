# Research: sources/rust/tests/ui/pattern/no-patterns-in-args.rs

## Purpose
Primary source comment: fn g3(u8); // Not yet. In the broader `pattern` UI-test area, this test covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.

## Important APIs/Data Structures
- Named Rust items in this source: fn `f1`, fn `f2`, fn `f3`, fn `g1`, fn `g2`, type `A1`, type `A2`, type `B1`, type `B2`, type `B3`.
- Important tested constructs: `@` bindings, foreign/unsafe syntax, match ergonomics binding modes.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: fn `f1`, fn `f2`, fn `f3`, fn `g1`, fn `g2`, type `A1`.
- Focused constructs in the file include `@` bindings, foreign/unsafe syntax, match ergonomics binding modes.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.

## Test/Build Signals
- No top-level `//@` directive is visible, so the file relies on default compile-fail UI-test behavior unless inline annotations indicate otherwise.
- Inline diagnostic annotations present: ERROR=5.
- Representative annotated diagnostics: ERROR `patterns aren't allowed in foreign function declarations`; ERROR `patterns aren't allowed in foreign function declarations`; ERROR `patterns aren't allowed in foreign function declarations`.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
