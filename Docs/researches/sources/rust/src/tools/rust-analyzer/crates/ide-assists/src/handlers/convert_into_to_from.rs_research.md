# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/convert_into_to_from.rs

## Purpose
This handler converts an `Into<Dest> for Src` implementation into the preferred equivalent `From<Src> for Dest` implementation, including method signature and body references.

## Important APIs/Data Structures
- `convert_into_to_from(acc, ctx)` is the assist handler.
- It uses `resolve_target_trait` with `FamousDefs::core_convert_Into` to verify the target trait.
- `mod_path_to_ast_with_factory` and `module.find_path` provide a usable path for replacing unqualified `Self` references in the old body.
- The handler inspects `ast::Impl`, trait generic args, `self_ty`, associated functions, params, return type, and body `NameRef`s.

## Control Flow
The handler finds an impl, extracts source type from `self_ty`, verifies the trait semantically resolves to `Into`, determines a module path for the source type, extracts destination type from the `Into` generic argument, and finds the associated function named `into`. The edit replaces the impl self type with the destination type, replaces the trait with `From<old_src>`, changes the return type to `Self`, replaces the parameter list with `val: Src`, renames `into` to `from`, rewrites `self` references in the body to `val`, and rewrites simple unqualified `Self` paths to the original source type path.

## Dependencies
The file depends on HIR trait resolution, famous definitions, path finding/configuration from the current module, syntax AST factories, and assist context configuration for path rendering.

## Integration Points
The assist is a `refactor_rewrite("convert_into_to_from")`. It is intended as a code-style refactor/diagnostic-like fix and uses semantic trait identity to avoid false positives for traits merely named `Into`.

## Risks
The transformation assumes a conventional `fn into(self) -> Dest` shape and rewrites all body `NameRef`s with text `self` or `Self` subject to simple path checks. Complex self types, generics, qualified `Self`, and path rendering can affect correctness. The generated `From<Src>` path is unqualified and depends on trait availability/imports.

## Test/Build Signals
Tests cover structs, enums, lifetimes, references, nested module paths, `Self` rewriting, and non-applicability for non-core `Into` traits. Assist snapshot tests verify full impl rewrites.
