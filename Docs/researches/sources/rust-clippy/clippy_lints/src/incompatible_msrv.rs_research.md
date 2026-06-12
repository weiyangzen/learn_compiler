# Research: sources/rust-clippy/clippy_lints/src/incompatible_msrv.rs

## Purpose
`incompatible_msrv.rs` implements the `INCOMPATIBLE_MSRV` late lint. It checks references to standard-library items against the configured minimum supported Rust version and reports APIs that stabilized after the active MSRV, including separate handling for const-stability in const contexts.

## Important APIs/data structures
The pass is `IncompatibleMsrv`, configured from `Conf.msrv` and `Conf.check_incompatible_msrv_in_tests`. `StdCrates` caches the crate numbers for std-family crates with stability metadata. `Availability` records either `FeatureEnabled` or `Since(RustcVersion)`. `availability_cache` memoizes `(DefId, needs_const)` lookups.

## Control flow
`check_expr` handles method calls, direct function calls, and path expressions. It avoids double-checking a callee path through `called_path`. `check_ty` checks type paths. Both paths call `emit_lint_if_under_msrv`, which filters non-std crates, std macro/desugaring expansions, test code when configured, and then compares the stability version with `msrv.current(cx)`. `get_def_id_availability` searches const or regular stability, falls back from const to regular stability, then climbs parent `DefId`s.

## Dependencies
The lint depends on rustc stability queries, HIR expression/type resolution, `clippy_utils::msrvs::Msrv`, `is_in_const_context`, `is_in_test`, and diagnostic helpers.

## Integration points
`lib.rs` registers it as a late pass with `IncompatibleMsrv::new(tcx, conf)`. It also integrates with local `clippy::msrv` attributes via `Msrv::current` and adds a cfg-related note through `is_under_cfg_attribute`.

## Risks
Macro and desugaring handling is intentionally conservative and may miss version-dependent macro behavior. Std crate lists can become stale. Parent stability fallback can hide item-specific mistakes if metadata is incomplete.

## Test/build signals
Relevant signals are UI tests covering std APIs above and below configured MSRV, const-stability differences, test-code filtering, cfg_attr MSRV overrides, and macro/desugaring exclusions. Build failures would usually come from rustc stability API or HIR pattern changes.
