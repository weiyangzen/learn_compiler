# Research: sources/rust-clippy/clippy_lints/src/extra_unused_type_parameters.rs

## Purpose
Implements `EXTRA_UNUSED_TYPE_PARAMETERS`, warning when function or inherent method type parameters are declared but never used in the callable signature/body in a useful way.

## Important APIs/Data Structures
`ExtraUnusedTypeParameters` stores `avoid_breaking_exported_api`. `TypeWalker` tracks candidate type parameters, inline bound spans, where-clause-bound parameters, and the function `Generics`.

## Control Flow
The pass checks free functions and inherent methods with nonempty generics, nonempty bodies, non-macro/proc-macro origins, and nonexported status when configured. `TypeWalker` starts with all explicit non-synthetic type params, removes params found in actual type use, records inline and where bounds, and suppresses params whose bounds contain nonexported traits. `emit_lint` builds either removal suggestions or help-only diagnostics when where clauses would be left invalid.

## Dependencies
Depends on Clippy config, rustc HIR generics and visitor APIs, effective visibility, proc-macro detection, and `trait_ref_of_method`.

## Integration Points
This lint respects `avoid_breaking_exported_api` to avoid suggesting public API changes. It only handles free functions and inherent impl methods, not trait methods.

## Risks
Generic span surgery is delicate around commas, inline bounds, all-generic-list removal, and where clauses. Bounds can represent API constraints even when the type parameter is not otherwise used.

## Test/Build Signals
Tests should cover single/multiple unused params, inline bounds, where bounds, all params unused, used params in nested types, empty bodies, exported API config, inherent vs trait methods, proc macros, and machine suggestions.
