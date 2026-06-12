# Research: sources/rust-clippy/clippy_lints/src/loops/mod.rs

## Purpose
This is the orchestration module for Clippy's loop-related late lint pass. It declares loop lint modules, defines all loop lint metadata, stores configuration, and dispatches HIR expressions to specialized checkers.

## Important APIs/data structures
The central type is `Loops { msrv, enforce_iter_loop_reborrow }`, constructed from `Conf`. It implements `LateLintPass::check_expr`. Helper methods `check_for_loop` and `check_for_loop_arg` coordinate per-loop checks. The module reexports shared helpers from `utils.rs`: `IncrementVisitor`, `InitializeVisitor`, and `make_iterator_snippet`.

## Control flow
`check_expr` first attempts to parse a `higher::ForLoop`. If present and not macro-expanded, it calls `check_for_loop` and then `never_loop` for block bodies. It separately handles non-expanded `loop` expressions for `never_loop`, `empty_loop`, `while_let_loop`, and `infinite_loop`. It calls `while_let_on_iterator` on every expression because that checker recognizes its own pattern. For `while` loops, it dispatches immutable-condition, float-condition, missing-spin-loop, and manual-while-let-some checks. For iterator method reductions such as `for_each`, `any`, `fold`, and `reduce`, it dispatches unused-enumerate-index and never-loop reduction checks.

## Dependencies
The module depends on rustc HIR loop shapes, Clippy higher-level loop parsers, diagnostic symbols, MSRV config, and each sibling loop submodule.

## Integration points
`impl_lint_pass!(Loops => [...])` registers all loop lints from this family. The order in `check_for_loop` matters: `manual_memcpy` runs first and suppresses several overlapping range-loop suggestions when it fires.

## Risks
Because this file controls ordering, adding a new loop lint can introduce duplicate diagnostics unless it is placed carefully. Macro filtering is split between generic expression checks and for-loop handling because desugared for loops are expansion-marked. Configuration must be passed through to submodules that need MSRV or reborrow policy.

## Test/build signals
Integration tests should verify dispatch order, no duplicate diagnostics for range loops, macro suppression, for/while/loop coverage, method-reduction coverage, and configuration-dependent behavior for MSRV and reborrow enforcement.
