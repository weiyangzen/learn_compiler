# Research: sources/rust/compiler/rustc_trait_selection/src/error_reporting/infer/nice_region_error/util.rs

## Purpose

This file provides shared helper logic for anonymous-region diagnostics. Its main job is to map a compiler region back to the function parameter that introduced it and to synthesize the parameter type that would result if that anonymous region were replaced by a named region.

## Important APIs/data structures

- `AnonymousParamInfo` stores the matched HIR parameter, synthesized `Ty`, late parameter region kind, parameter type span, and whether the parameter is first.
- `find_param_with_region(tcx, generic_param_scope, anon_region, replace_region)` is the public helper.
- `NiceRegionError::find_param_with_region` forwards to the free helper using the reporter's `tcx` and scope.
- `NiceRegionError::is_return_type_anon` detects whether a region appears in the user-written return type, including async future output.
- `NiceRegionError::includes_region` checks collected late-bound regions for a named region `DefId`.
- `NiceRegionError::is_self_anon` detects method receiver cases where the first parameter corresponds to `self`.

## Control flow

`find_param_with_region` first accepts only late parameter regions and early parameter regions that can be converted to a named late parameter kind through the generic scope. It rejects closures, finds the owning body and function declaration, liberates late-bound regions from the function signature, then scans body parameters in lockstep with input types. For each input type it uses `fold_regions` to replace the anonymous region with the requested region and records whether a replacement happened. On the first match it returns the HIR parameter, synthesized type, span from the function declaration input, and index metadata.

## Dependencies

The file depends on `TyCtxt` HIR/body/function-signature queries, region folding, `Binder`, `TypeFoldable`, and the shared `NiceRegionError` state. Async return detection depends on `TypeErrCtxt::get_impl_future_output_ty`.

## Integration points

`named_anon_conflict.rs` and `static_impl_trait.rs` use this helper to point diagnostics at parameters and produce replacement suggestions. `is_return_type_anon` and `is_self_anon` are supporting predicates for other nice region reporters in this directory.

## Risks

The helper assumes a body-backed local function declaration and skips closures. Extern C variadic handling uses the function signature input count, while normal functions assert that input and body parameter lengths match. Region replacement works on lowered types, so the synthesized type can differ in formatting from user-written syntax. Async return handling requires correctly unwrapping the future output or it can miss anonymous lifetimes in async functions.

## Test/build signals

Tests should cover late-bound and early-bound anonymous regions, variadic functions, methods with `self`, closures being ignored, async functions, and replacement of nested parameter lifetimes. Build signals are successful HIR/body lookups and stable type folding behavior across region representation changes.
