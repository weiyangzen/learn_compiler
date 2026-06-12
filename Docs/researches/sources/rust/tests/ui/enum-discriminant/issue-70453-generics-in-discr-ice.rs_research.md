# Research: sources/rust/tests/ui/enum-discriminant/issue-70453-generics-in-discr-ice.rs

## Purpose
`sources/rust/tests/ui/enum-discriminant/issue-70453-generics-in-discr-ice.rs` is a rustc UI-test source focused on enum discriminant assignment, representation, niche layout, and CTFE discriminant evaluation. The file is driven by compiletest directives and embedded source expectations; it has 17 lines and 450 bytes. The expected behavior is primarily a diagnostic test, using inline `//~` annotations rather than a run-pass assertion.

## Important APIs/Data Structures
- Crate attributes: `#![feature(core_intrinsics)]`.
- Item attributes include `#[repr(usize)]`.
- Declared Rust items: `enum MyWeirdOption`, `fn main`.
- Item-kind counts: `enum`=1, `fn`=1.
- `MyWeirdOption` variants include `None`, `Some`.
- Macro calls visible in the test include `assert_eq!`.

## Control Flow
- `main` is the runtime entry point when the test is run; it either executes assertions/constructions or exists only to make the crate complete for a diagnostic scenario.
- Assertions are part of the observable behavior and turn layout, cast, macro, or expression results into run-pass checks.
- Inline diagnostics expected by compiletest: `//~^ ERROR parameter \`T\` is never used`; `//~^ ERROR generic parameters may not be used in enum discriminant values`.

## Dependencies
- Imports: `use core::intrinsics::discriminant_value`.
- External crates: `extern crate core`.
- Unstable features enabled or expected: `core_intrinsics`.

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
- Contains source assertions, giving run-pass tests concrete runtime or const-evaluation checks.
