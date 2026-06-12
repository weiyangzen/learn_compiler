# Research: sources/rust/tests/ui/enum-discriminant/niche.rs

## Purpose
`sources/rust/tests/ui/enum-discriminant/niche.rs` is a rustc UI-test source focused on enum discriminant assignment, representation, niche layout, and CTFE discriminant evaluation. The file is driven by compiletest directives and embedded source expectations; it has 110 lines and 4065 bytes. Harness outcome directives visible in the source: `run-pass`.

## Important APIs/Data Structures
- Test directives: `run-pass`.
- Crate attributes: `#![allow(unreachable_patterns)]`.
- Item attributes include `#[repr(u8)]`, `#[allow(dead_code)]`, `#[allow(dead_code)]`, `#[allow(dead_code)]`, `#[allow(dead_code)]`.
- Declared Rust items: `enum WithWraparoundInvalidValues`, `enum Foo`, `enum Infallible`, `enum E1`, `enum E2`, `fn main`, `const OVERFLOW`, `const MORE_OVERFLOW`.
- Item-kind counts: `const`=2, `enum`=5, `fn`=1.
- `WithWraparoundInvalidValues` variants include `X`, `Y`, `B`, `C`, `_`.
- `Infallible` variants include `so`, `V2`, `V3`, `V4`, `overflowing`, `causing`, `_02`, `_03`, ... (262 total).
- Macro calls visible in the test include `assert_eq!`, `panic!`, `unreachable!`.

## Control Flow
- `main` is the runtime entry point when the test is run; it either executes assertions/constructions or exists only to make the crate complete for a diagnostic scenario.
- Branching is explicit through `match` or `if`, so the test can verify variant selection, expression typing, or diagnostic span placement across arms/branches.
- Assertions are part of the observable behavior and turn layout, cast, macro, or expression results into run-pass checks.
- No inline `//~` diagnostics are present, so success is checked by compilation or execution rather than matched error text.

## Dependencies
- The file relies only on the Rust test harness and standard prelude/core behavior visible in the source; no auxiliary files are consulted for this report.

## Integration Points
- Belongs to `tests/ui/enum-discriminant`, so it integrates with rustc compiletest as a focused regression or behavior check for enum discriminant assignment, representation, niche layout, and CTFE discriminant evaluation.
- `//@` directives are the primary contract with compiletest, controlling revisions, editions, flags, run mode, auxiliary crates, or environment settings.
- It touches enum layout/discriminant logic shared by type checking, constant evaluation, pattern matching, niche optimization, and codegen discriminant reads.

## Risks
- Representation, discriminant, and variant-layout behavior is easy to regress because it spans type checking, const evaluation, layout calculation, and codegen.

## Test/Build Signals
- Compiletest directives found: `run-pass`.
- Embedded diagnostic annotations: `0`.
- Contains `fn main`, so a run-pass directive can execute source-level assertions when present.
- Contains source assertions, giving run-pass tests concrete runtime or const-evaluation checks.
