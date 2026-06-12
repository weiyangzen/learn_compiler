# Research: sources/rust/compiler/rustc_passes/src/lib.rs

## Purpose
This file is the module root and provider hub for the `rustc_passes` crate. It declares pass modules and exposes one `provide` function that registers this crate's query implementations with `rustc_middle`.

## Important APIs/data structures
The only public API in this file is `pub fn provide(providers: &mut Providers)`. Public modules include `abi_test`, `dead`, `entry`, `hir_id_validator`, `input_stats`, `layout_test`, and `stability`; other modules are crate-private implementation details.

## Control flow
`provide` calls each submodule's `provide` function in sequence: attribute checks, dead code, debugger visualizers, diagnostic items, entry, lang items, lib features, reachability, stability, upvars, and export checks. It then directly assigns `providers.check_externally_implementable_items` to `eii::check_externally_implementable_items`.

## Dependencies
The file depends on `rustc_middle::query::Providers` and all listed sibling modules. Its role is wiring; it does not perform analysis itself.

## Integration points
The compiler driver calls this crate-level `provide` when assembling the global provider table. Any query implemented in a submodule must be registered here or it will not be visible to `TyCtxt` query execution.

## Risks
Provider registration order can matter when modules overwrite fields using `*providers = Providers { ... ..*providers }`, though normal query providers should be independent. Adding a pass without adding it here silently leaves it unused. Making an implementation module private or public changes crate API exposure but not provider behavior.

## Test/build signals
Build failure quickly catches missing module declarations or renamed providers. Behavioral tests for submodules indirectly validate that `provide` registered each query. A compiler bootstrap that reaches all query paths is the broad integration signal.
