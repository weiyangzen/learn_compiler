# Research: sources/rust-clippy/clippy_lints/src/unwrap.rs

## Purpose
Implements `PANICKING_UNWRAP` and `UNNECESSARY_UNWRAP`, analyzing `if` conditions that prove an `Option` or `Result` unwrap will always fail or cannot fail.

## Important APIs/Data Structures
`Unwrap` stores MSRV. `UnwrappableVariablesVisitor` maintains a stack of `UnwrapInfo`; `UnwrappableKind` distinguishes `Option` and `Result`; `Local` tracks a pure local or field-projection chain; `MutationVisitor` uses `ExprUseVisitor` to detect intervening mutation.

## Control Flow
`check_fn` walks each non-expanded function with `UnwrappableVariablesVisitor`. The visitor collects `is_some`/`is_none`/`is_ok`/`is_err` facts from if conditions, visits then and else branches with inverted truth where needed, suppresses facts if the checked local is mutated, and lints matching `unwrap`, `expect`, or `unwrap_err` calls as unnecessary or panicking.

## Dependencies
Depends on `clippy_utils` MSRV and HIR helpers, rustc HIR visitors, typeck, field indices, expression-use analysis, MIR place projections, diagnostics, and diagnostic item symbols for Option/Result methods.

## Integration Points
Runs as a late function-body analysis pass. It integrates with rustc's expression-use visitor for mutation safety and with Clippy's MSRV helper to tune `if let` chain advice.

## Risks
The analysis is path- and syntax-limited: it tracks conditional facts within `if` branches but not assignments outside that shape. Mutation, field projections, `as_ref`/`as_mut`, macro contexts, closures, and span-context equality are all delicate false-positive controls.

## Test/Build Signals
UI tests should cover safe and panicking unwraps, `unwrap_err`, `expect`, boolean combinations, negation, else branches, field accesses, mutation between check and unwrap, closures, macros, and MSRV-dependent help. Build signals are strong because it touches rustc expression-use internals.
