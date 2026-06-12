# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/introduce_named_type_parameter.rs

## Purpose
This handler implements `introduce_named_type_parameter`, converting an `impl Trait` function parameter type into a named generic type parameter and updating the function signature accordingly.

## Important APIs/Data Structures
- `introduce_named_type_parameter(acc, ctx)` is the assist entry point.
- `suggest_name::NameGenerator::for_impl_trait_as_generic` proposes a non-conflicting generic type parameter name from trait bounds.
- `non_default_bounds` filters out a sole default `Sized` bound.
- `editor.add_generic_param` inserts the generated type parameter into the function's generic parameter list.

## Control Flow
The assist finds an `ast::ImplTraitType` at the cursor, verifies it belongs to a function parameter, and obtains the function plus the impl trait's bound list. During editing, it gathers existing generic parameter names and textual representations to avoid collisions. It generates a type parameter name, discards the bound list if it is only `Sized`, builds a type parameter with any remaining bounds, and creates a simple type reference using the new name.

The edit replaces the `impl Trait` syntax with the generated type name and adds the corresponding generic parameter to the function. If snippet support is enabled, it places a tab stop before the inserted type parameter.

## Dependencies
The implementation depends on syntax AST traversal for parameter and function ancestry, `ide_db::syntax_helpers::suggest_name`, `itertools::collect_vec`, and syntax editor generic-parameter insertion support.

## Integration Points
The assist uses `AssistId::refactor_rewrite("introduce_named_type_parameter")` and emits edits through the current file builder. It integrates with snippet capability to make the new generic name easy to edit.

## Risks
The assist only handles `impl Trait` in function argument position. It does not analyze where-clause opportunities or merge duplicate bounds with existing generics. Existing lifetime and const generics are included by text in the collision-avoidance set, which is pragmatic but syntax-based.

## Test/Build Signals
Tests cover simple trait bounds, default `Sized` elision, existing generic lists, name collision handling, and snippet-capable insertion behavior.
