# Research: sources/rust/tests/ui/enum/enum-to-float-cast.rs

## Purpose
`sources/rust/tests/ui/enum/enum-to-float-cast.rs` is a rustc UI-test source focused on enum syntax, variant construction, matching, casts, namespace behavior, and representation diagnostics. The file is driven by compiletest directives and embedded source expectations; it has 21 lines and 344 bytes. The expected behavior is primarily a diagnostic test, using inline `//~` annotations rather than a run-pass assertion.

## Important APIs/Data Structures
- Declared Rust items: `enum E`, `enum F`, `fn main`, `static C0`, `static C1`.
- Item-kind counts: `enum`=2, `fn`=1, `static`=2.
- `E` variants include `L0`, `H0`.
- `F` variants include `L1`, `H1`.
- Macro calls visible in the test include `assert_eq!`.

## Control Flow
- There is no ordinary `main` entry point; control flow is exercised during parsing, name resolution, type checking, const evaluation, or auxiliary-crate compilation.
- Assertions are part of the observable behavior and turn layout, cast, macro, or expression results into run-pass checks.
- Inline diagnostics expected by compiletest: `static C0: f32 = E::L0 as f32; //~ ERROR casting`; `static C1: f32 = F::H1 as f32; //~ ERROR casting`.

## Dependencies
- The file relies only on the Rust test harness and standard prelude/core behavior visible in the source; no auxiliary files are consulted for this report.

## Integration Points
- Belongs to `tests/ui/enum`, so it integrates with rustc compiletest as a focused regression or behavior check for enum syntax, variant construction, matching, casts, namespace behavior, and representation diagnostics.
- Inline `//~` annotations bind compiler diagnostics to exact source spans and message fragments, making this file sensitive to diagnostic wording and recovery changes.
- It touches enum item lowering, variant namespace resolution, pattern/constructor checking, cast rules, representation sizing, and exhaustiveness diagnostics.

## Risks
- Diagnostic wording, labels, or recovery spans are part of the contract; compiler refactors can require deliberate expectation updates.
- Representation, discriminant, and variant-layout behavior is easy to regress because it spans type checking, const evaluation, layout calculation, and codegen.

## Test/Build Signals
- No `//@` directive is present in the source; compiletest defaults and inline diagnostics define the build expectation.
- Embedded diagnostic annotations: `2`.
- Contains source assertions, giving run-pass tests concrete runtime or const-evaluation checks.
