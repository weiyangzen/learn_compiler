# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/generate_delegate_methods.rs

## Purpose

This handler implements the `generate_delegate_methods` grouped generate assist. For a selected struct field, it offers one action per visible method on the field type and generates an inherent method on the enclosing struct that forwards to that field.

## Important APIs and Data Structures

- `generate_delegate_methods(acc, ctx)` is the assist entry point.
- Record fields use their field name; tuple fields use their positional index string.
- HIR type resolution and `autoderef` enumerate methods on the field type and deref targets.
- `FxHashSet` deduplicates method names discovered across autoderef steps.
- `find_struct_impl` locates an existing impl block for the struct or reports that a method name collision already exists.
- `PathTransform::generic_transformation` rewrites source method signatures into the target struct scope.
- `convert_param_list_to_arg_list` turns generated method params into forwarding call arguments.

## Control Flow

The assist first requires `ctx.config.code_action_grouping`; without grouping it is not offered. It locates the enclosing struct and selected record or tuple field, resolves the field type, walks autoderef types, and collects visible methods with a self parameter. Methods are sorted by name and offered as separate grouped assists.

For a chosen method, the edit obtains the source function syntax, transforms generic paths from the method source scope to the struct scope when possible, copies visibility, async/const/unsafe/gen modifiers, generic params, where clauses, params, and return type, and builds a method body that calls `self.field.method(args...)`. Async methods append `.await`.

The generated function is inserted into an existing impl block when one is suitable, creates an assoc item list for an empty impl, or creates a new impl after the struct with matching generics and where clause. Snippet support annotates the inserted function.

## Dependencies

The handler depends on HIR method visibility and type autoderef, syntax AST factories, path transformation, local assist utilities for impl discovery and arg-list conversion, and code-action grouping support.

## Integration Points

Each method is registered under `GroupLabel("Generate delegate methods...")` with `AssistKind::Generate` and a per-method index. It integrates with existing impl blocks through `find_struct_impl`, avoiding generation when the target method name already exists.

## Risks

Signature rewriting is the main risk, especially for `Self` references, generics, where clauses, lifetimes, and methods originating from macro expansions. Forwarding async methods by awaiting the field call assumes the delegate method itself remains async. Visibility filtering uses the current module, so cross-module private methods are correctly hidden but visibility edge cases are sensitive. Duplicate method names across autoderef targets are deduplicated by name only.

## Test and Build Signals

Tests cover creating new impl blocks, updating empty impl blocks, indentation in modules, tuple structs, copying attributes/modifiers/generics, autoderef method discovery, preserving where clauses, replacing `Self` references including nested/generic/lifetime cases and macro-origin methods, visibility rejection, existing method-name rejection, and grouping-disabled inapplicability.
