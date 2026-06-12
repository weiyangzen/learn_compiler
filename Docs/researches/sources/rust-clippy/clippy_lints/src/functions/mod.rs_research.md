# Research: sources/rust-clippy/clippy_lints/src/functions/mod.rs

## Purpose

`functions/mod.rs` declares and dispatches Clippy's function-related lints for argument counts, line counts, must-use attributes, result error types, raw pointer safety, parameter naming, `impl Trait`, `&Option`, and getter correctness.

## Important APIs/Data Structures

It defines two passes: `EarlyFunctions` for `DUPLICATE_UNDERSCORE_ARGUMENT` and `Functions` for the late lints. `Functions` stores thresholds and configuration-derived state: `too_many_arguments_threshold`, `too_many_lines_threshold`, `large_error_threshold`, `large_error_ignored`, `avoid_breaking_exported_api`, allowed renamed trait IDs, and `Msrv`.

## Control Flow

`EarlyFunctions::check_fn` delegates to `duplicate_underscore_argument`. `Functions::check_fn` dispatches to argument count, line count, raw pointer deref, getter, impl-trait, and ref-option checks. `check_item`, `check_impl_item`, `check_trait_item`, and `check_expr` route item/method/trait/closure cases to the must-use and result helpers plus specialized modules.

## Dependencies

Dependencies include Clippy configuration, path lookup for configured type and trait names, MSRV, rustc AST and HIR visitor APIs, effective visibility, `TyCtxt`, and local submodules in `functions/`.

## Integration Points

This is the integration hub for the function lint family. It wires configuration into helper modules and ensures each lint receives the correct HIR hook for item functions, methods, trait items, closures, and expressions.

## Risks

Dispatcher risk is mostly coverage and configuration drift: a helper can miss cases if not called from all relevant hooks, while exported API and ignored-type settings must be resolved correctly through path lookup. Because many lints share hooks, performance and duplicate diagnostics should be watched.

## Test/Build Signals

Build signals are that all submodules compile under the aggregated lint pass and configuration fields resolve. Test signals should include pass registration, config-driven thresholds/ignored paths, item/method/trait/closure coverage, and no duplicate diagnostics across hooks.
