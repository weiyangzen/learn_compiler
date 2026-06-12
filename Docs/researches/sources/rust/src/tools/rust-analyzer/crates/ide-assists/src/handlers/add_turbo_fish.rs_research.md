# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/add_turbo_fish.rs

## Purpose
This handler adds turbofish generic arguments (`::<_>`) to calls of generic functions or methods. In let-binding contexts it can also offer a related assist to add `: _` type ascription before the assignment operator.

## Important APIs/Data Structures
`add_turbo_fish` is the handler. It targets either an `ast::PathSegment` or `ast::MethodCallExpr` via `Either`. `get_fish_head` builds an `ast::GenericArgList` containing placeholder type args. The handler uses `NameRefClass` and `Definition` to resolve the referenced function and count type/const generic parameters.

## Control Flow
The handler finds a path segment at the cursor, or an argumentless callable expression after the call. It rejects targets that already have generic args. It resolves the name reference to a HIR function and rejects non-generic functions. If the cursor is in an untyped `let`, it registers an additional `add_type_ascription` assist that inserts `: _` after the pattern and a semicolon if needed. It then registers `add_turbo_fish`, triggers parameter hints, inserts or replaces the generic arg list before the call arg list or at the path segment end, and annotates placeholder args when snippets are available.

## Dependencies
It depends on `either`, `ide_db::defs::{Definition, NameRefClass}`, syntax AST factory/editor APIs, `HasArgList`, `HasGenericArgs`, and local assist context/accumulator types.

## Integration Points
The assist registers `AssistId::refactor_rewrite("add_turbo_fish")` and the related `add_type_ascription`. It integrates with semantic name classification, HIR generic parameter data, snippet placeholders, and parameter-hint triggering.

## Risks
The after-call fallback only applies to argumentless calls. Generic argument count includes type and const params but ignores lifetime params, matching turbofish syntax expectations. Multiple assists can be offered from the same handler, so labels and applicability must remain distinct. Existing type ascriptions suppress the related assist but not turbofish.

## Test/Build Signals
Local tests use `check_assist`, `check_assist_by_label`, `check_assist_not_applicable`, and label-specific non-applicability checks. They cover functions, methods, multiple generics, const generics, lifetime generics, after-call placement, snippets, non-generic functions, already-present turbofish, and the let-binding type-ascription companion assist.
