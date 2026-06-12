# Research: sources/rust/tests/ui/enum-discriminant/ptr_niche.rs

## Purpose
`sources/rust/tests/ui/enum-discriminant/ptr_niche.rs` is a rustc UI-test source focused on enum discriminant assignment, representation, niche layout, and CTFE discriminant evaluation. The file is driven by compiletest directives and embedded source expectations; it has 42 lines and 1369 bytes. Harness outcome directives visible in the source: `run-pass`.

## Important APIs/Data Structures
- Test directives: `run-pass`.
- Crate attributes: `#![feature(rustc_attrs, pattern_types, pattern_type_macro)]`.
- Item attributes include `#[derive(Copy, Clone)]`.
- Declared Rust items: `struct PointerWithRange`, `fn main`.
- Item-kind counts: `fn`=1, `struct`=1.
- Macro calls visible in the test include `assert!`, `assert_eq!`, `pattern_type!`.

## Control Flow
- `main` is the runtime entry point when the test is run; it either executes assertions/constructions or exists only to make the crate complete for a diagnostic scenario.
- Assertions are part of the observable behavior and turn layout, cast, macro, or expression results into run-pass checks.
- No inline `//~` diagnostics are present, so success is checked by compilation or execution rather than matched error text.

## Dependencies
- Imports: `use std::{ptr, mem, pat::pattern_type}`.
- Unstable features enabled or expected: `rustc_attrs`, `pattern_types`, `pattern_type_macro`.

## Integration Points
- Belongs to `tests/ui/enum-discriminant`, so it integrates with rustc compiletest as a focused regression or behavior check for enum discriminant assignment, representation, niche layout, and CTFE discriminant evaluation.
- `//@` directives are the primary contract with compiletest, controlling revisions, editions, flags, run mode, auxiliary crates, or environment settings.
- It touches enum layout/discriminant logic shared by type checking, constant evaluation, pattern matching, niche optimization, and codegen discriminant reads.

## Risks
- Representation, discriminant, and variant-layout behavior is easy to regress because it spans type checking, const evaluation, layout calculation, and codegen.
- Unsafe code, transmute, raw pointers, or unions make the test sensitive to validity/layout rules and target assumptions.
- Feature gates and compile flags are test inputs; removing or renaming them changes the scenario rather than just the harness metadata.

## Test/Build Signals
- Compiletest directives found: `run-pass`.
- Embedded diagnostic annotations: `0`.
- Contains `fn main`, so a run-pass directive can execute source-level assertions when present.
- Contains source assertions, giving run-pass tests concrete runtime or const-evaluation checks.
