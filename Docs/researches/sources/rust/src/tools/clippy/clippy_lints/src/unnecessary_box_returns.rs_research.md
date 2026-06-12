# Research: sources/rust/src/tools/clippy/clippy_lints/src/unnecessary_box_returns.rs

## Purpose
This lint detects functions, trait items, and inherent methods returning `Box<T>` when `T` is sized and below a configurable size threshold, suggesting returning `T` directly.

## Important APIs/Data Structures
The pass is `UnnecessaryBoxReturns { avoid_breaking_exported_api, maximum_size }`. The central helper is `check_fn_item(cx, decl, def_id, name)`.

## Control Flow
The helper skips exported APIs when configured, skips function names containing `box`, requires an explicit return type, resolves the actual return type from the function signature, extracts `boxed_ty`, and lints if the boxed type is sized and `approx_ty_size` is within threshold. Trait functions, inherent impl functions, and free functions all delegate to this helper; trait impl methods are skipped.

## Dependencies
It depends on `clippy_config::Conf`, effective visibility, rustc function signatures, `Ty::boxed_ty`, `approx_ty_size`, and Clippy diagnostic suggestions.

## Integration Points
This standalone `LateLintPass` declares `UNNECESSARY_BOX_RETURNS`. It respects global Clippy configuration for exported APIs and size threshold.

## Risks
Changing a return type requires updating return expressions and callers, so suggestions are unspecified. The name-based exemption may miss real issues in functions containing `box`, and the size heuristic is approximate.

## Test/Build Signals
Tests should cover free functions, trait declarations, inherent methods, trait impl methods skipped, exported API suppression, unsized returns, size threshold behavior, and names containing `box`. Build risk comes from rustc signature and type-size helper changes.
