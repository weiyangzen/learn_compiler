# Research: sources/rust/src/tools/rust-analyzer/crates/hir-expand/src/builtin.rs

## Purpose
This file is the public module hub for builtin macro expansion support. It groups the builtin quote helper, attribute macros, derive macros, and function-like macros, then re-exports the expander enums and lookup functions that the rest of `hir-expand` uses.

## Important APIs/Data Structures
- `pub mod quote` exposes the local quasi-quote macro used by builtin expanders to synthesize token trees.
- `BuiltinAttrExpander`, `find_builtin_attr`, and `pseudo_derive_attr_expansion` are re-exported from `builtin/attr_macro.rs`.
- `BuiltinDeriveExpander` and `find_builtin_derive` are re-exported from `builtin/derive_macro.rs`.
- `BuiltinFnLikeExpander`, `EagerExpander`, `find_builtin_macro`, and `include_input_to_file_id` are re-exported from `builtin/fn_macro.rs`.

## Control Flow
This module contains no runtime control flow of its own. Its role is compile-time namespace wiring: sibling modules implement expansion behavior, and external code imports those capabilities through this single `builtin` facade.

## Dependencies
The file depends only on local submodules. It uses `#[macro_use]` for `quote` so the local `quote!` macro is available to the builtin implementation modules.

## Integration Points
`db.rs` imports the re-exported expander types and dispatches through them via `TokenExpander` and `MacroDefKind`. Name-resolution and macro collection code can use `find_builtin_attr`, `find_builtin_derive`, and `find_builtin_macro` without knowing the underlying file layout.

## Risks
Because this is a facade, the primary risk is an export drift: adding a builtin expander in a submodule but failing to re-export its lookup or type here can make it unavailable to the broader macro pipeline. The `#[macro_use]` relationship also means quote macro visibility depends on this module declaration order.

## Test/Build Signals
There are no direct tests in this file. Any missing module, duplicate export, or visibility issue is caught at compile time. Runtime confidence comes from tests in the submodules and from macro expansion tests that resolve builtins through the public re-exports.
