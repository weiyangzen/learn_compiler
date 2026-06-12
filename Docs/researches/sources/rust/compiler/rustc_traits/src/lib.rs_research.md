# Research: sources/rust/compiler/rustc_traits/src/lib.rs

## Purpose
This is the root of the `rustc_traits` crate. It wires trait-related query provider modules into rustc's provider table and re-exports selected type-op helpers.

## Important APIs/Data Structures
The key API is `provide(p: &mut Providers)`. It registers modules for dropck, obligation evaluation, implied bounds, projection normalization, erasing-region normalization, type operations, codegen selection, and coroutine hidden types.

## Control Flow
Compilation loads the private modules, then `provide` calls each module's `provide` function in sequence. It assigns standalone provider fields for `codegen_select_candidate` and `coroutine_hidden_types`.

## Dependencies
The root depends on `rustc_middle::query::Providers` and re-exports APIs from `rustc_trait_selection` and local `type_op`.

## Integration Points
The crate-level `provide` function is called by the compiler's query setup. Without it, the query declarations in `rustc_middle` would have no implementation for this crate's responsibilities.

## Risks
Provider registration order is usually not semantic, but missing a module call leaves a query unimplemented. Re-export changes can break diagnostics or NLL code paths that call these helpers directly.

## Test/Build Signals
The best signal is a successful compiler build with all `rustc_traits` providers linked. Query smoke tests that touch projection normalization, dropck, and codegen selection validate registration coverage.
