# Research: sources/rust/src/tools/clippy/clippy_lints/src/unwrap.rs

## Purpose
This file implements `PANICKING_UNWRAP` and `UNNECESSARY_UNWRAP`. It detects `unwrap`, `unwrap_err`, and `expect` calls that are known to panic or known to be unnecessary after checking an `Option` or `Result` variant.

## Important APIs/Data Structures
- `Unwrap` stores MSRV configuration.
- `UnwrappableVariablesVisitor` tracks branch-local `UnwrapInfo` values.
- `UnwrappableKind` distinguishes `Option` and `Result`.
- `Local` models pure local variables and field-access chains while ignoring field spans in equality.
- `MutationVisitor` uses `ExprUseVisitor` to reject cases where the checked place may be mutated between check and unwrap.
- `AsRefKind` supports suggestions involving `.as_ref()` and `.as_mut()`.

## Control Flow
`check_fn` walks each non-expanded function with `UnwrappableVariablesVisitor`. The visitor collects facts from `if` conditions such as `x.is_some()`, `x.is_none()`, `x.is_ok()`, and `x.is_err()`, including negation and boolean conjunction/disjunction. For each then/else branch, it rejects facts if the target local is mutably borrowed or mutated, then scans for matching unwrap/expect calls. Matching safe unwraps emit `UNNECESSARY_UNWRAP` with `if let`/match guidance; matching unsafe unwraps emit `PANICKING_UNWRAP`.

## Dependencies
The implementation depends on Clippy config, MSRV gates, source snippets, `higher::If`, local place and potential mutation utilities, rustc HIR visitors, `ExprUseVisitor`, MIR place projections, diagnostic symbols, and type diagnostic names.

## Integration Points
The pass runs per function and avoids closures inside the visitor because closures are visited by their own `check_fn`. It integrates with Clippy's MSRV logic to decide whether to mention `if let` chains.

## Risks
The lint performs branch-local reasoning, not full control-flow or assignment tracking, so known problems include assignments outside conditions. Mutation detection is conservative and intentionally permits `.as_mut()` because it preserves the variant. Field-projection logic must stay aligned with rustc place projection semantics.

## Test/Build Signals
Tests should cover `Option` and `Result`, `unwrap`, `unwrap_err`, `expect`, negated and compound conditions, field access, mutations, `.as_ref()`/`.as_mut()`, closures, macros, and MSRV-dependent help. Build failures are likely around `ExprUseVisitor`, place projections, or HIR visitor APIs.
