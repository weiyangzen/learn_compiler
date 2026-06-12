# Research: sources/rust/tests/ui/expr/compound-assignment/eval-order.rs

## Purpose
`sources/rust/tests/ui/expr/compound-assignment/eval-order.rs` is a rustc UI-test source focused on expression semantics for blocks, if expressions, compound assignment, copying, and control-flow typing. The file is driven by compiletest directives and embedded source expectations; it has 76 lines and 1740 bytes. Harness outcome directives visible in the source: `run-pass`.

## Important APIs/Data Structures
- Test directives: `run-pass`.
- Declared Rust items: `enum Side`, `struct Wrapper`, `struct Custom`, `impl AddAssign<()> for Custom`, `fn primitive_compound`, `fn generic_compound`, `fn custom_compound`, `fn add_assign`, `fn main`.
- Item-kind counts: `enum`=1, `fn`=5, `impl`=1, `struct`=2.
- `Side` variants include `Lhs`, `Rhs`.
- Macro calls visible in the test include `assert!`, `matches!`.

## Control Flow
- `main` is the runtime entry point when the test is run; it either executes assertions/constructions or exists only to make the crate complete for a diagnostic scenario.
- Assertions are part of the observable behavior and turn layout, cast, macro, or expression results into run-pass checks.
- No inline `//~` diagnostics are present, so success is checked by compilation or execution rather than matched error text.

## Dependencies
- Imports: `use std::ops::AddAssign`.

## Integration Points
- Belongs to `tests/ui/expr`, so it integrates with rustc compiletest as a focused regression or behavior check for expression semantics for blocks, if expressions, compound assignment, copying, and control-flow typing.
- `//@` directives are the primary contract with compiletest, controlling revisions, editions, flags, run mode, auxiliary crates, or environment settings.
- It touches expression typing/lowering, diverging expressions, branch coercions, evaluation order, and diagnostic recovery for expression forms.

## Risks
- Main risk is under-specifying the regression: simplifying the source can accidentally remove the exact compiler path the UI test protects.

## Test/Build Signals
- Compiletest directives found: `run-pass`.
- Embedded diagnostic annotations: `0`.
- Contains `fn main`, so a run-pass directive can execute source-level assertions when present.
- Contains source assertions, giving run-pass tests concrete runtime or const-evaluation checks.
