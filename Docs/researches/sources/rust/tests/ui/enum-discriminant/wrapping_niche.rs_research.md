# Research: sources/rust/tests/ui/enum-discriminant/wrapping_niche.rs

## Purpose
`sources/rust/tests/ui/enum-discriminant/wrapping_niche.rs` is a rustc UI-test source focused on enum discriminant assignment, representation, niche layout, and CTFE discriminant evaluation. The file is driven by compiletest directives and embedded source expectations; it has 24 lines and 410 bytes. The expected behavior is primarily a diagnostic test, using inline `//~` annotations rather than a run-pass assertion.

## Important APIs/Data Structures
- Crate attributes: `#![feature(rustc_attrs)]`.
- Item attributes include `#[repr(u16)]`, `#[rustc_dump_layout(debug)]`, `#[repr(i16)]`, `#[rustc_dump_layout(debug)]`.
- Declared Rust items: `enum UnsignedAroundZero`, `enum SignedAroundZero`, `fn main`.
- Item-kind counts: `enum`=2, `fn`=1.
- `UnsignedAroundZero` variants include `A`, `B`, `C`.
- `SignedAroundZero` variants include `A`, `B`, `C`.

## Control Flow
- `main` is the runtime entry point when the test is run; it either executes assertions/constructions or exists only to make the crate complete for a diagnostic scenario.
- Branching is explicit through `match` or `if`, so the test can verify variant selection, expression typing, or diagnostic span placement across arms/branches.
- Inline diagnostics expected by compiletest: `//~^ ERROR: layout_of`; `//~^ ERROR: layout_of`.

## Dependencies
- Unstable features enabled or expected: `rustc_attrs`.

## Integration Points
- Belongs to `tests/ui/enum-discriminant`, so it integrates with rustc compiletest as a focused regression or behavior check for enum discriminant assignment, representation, niche layout, and CTFE discriminant evaluation.
- Inline `//~` annotations bind compiler diagnostics to exact source spans and message fragments, making this file sensitive to diagnostic wording and recovery changes.
- It touches enum layout/discriminant logic shared by type checking, constant evaluation, pattern matching, niche optimization, and codegen discriminant reads.

## Risks
- Diagnostic wording, labels, or recovery spans are part of the contract; compiler refactors can require deliberate expectation updates.
- Representation, discriminant, and variant-layout behavior is easy to regress because it spans type checking, const evaluation, layout calculation, and codegen.
- Feature gates and compile flags are test inputs; removing or renaming them changes the scenario rather than just the harness metadata.

## Test/Build Signals
- No `//@` directive is present in the source; compiletest defaults and inline diagnostics define the build expectation.
- Embedded diagnostic annotations: `2`.
- Contains `fn main`, so a run-pass directive can execute source-level assertions when present.
