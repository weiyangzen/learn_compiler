# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/goto_type_definition.rs

## Purpose

This file implements "Go to Type Definition", resolving an expression, pattern, self parameter, type syntax, field, or implicit format argument to the definitions that make up its type. It focuses on navigating from a use site to ADTs, traits, impl-trait bounds, dyn traits, and associated type parent traits contained in the inferred or resolved type.

## Important APIs/Data Structures

The main API is `pub(crate) fn goto_type_definition(db, FilePosition) -> Option<RangeInfo<Vec<NavigationTarget>>>`. It uses a local `push` closure to convert `Definition` to unique navigation targets and a `process_ty` closure to walk a `hir::Type`.

The type walk strips references and collects ADTs, dyn traits, impl-trait bounds, and associated-type parent traits. It also handles `GenericParam::ConstParam` for implicit format-arg type lookup.

## Control Flow

The function parses the file, selects the best token, and initializes an empty navigation result vector. It first checks whether the cursor is inside an implicit format-args template; if so, it maps the format resolution to a value-like definition with a type and processes that type.

For normal syntax, it records the original token range, descends into macros without opaque expansions, and walks token ancestors with macro context. The ancestor walk stops at `TokenTree` when inside a macro call to avoid returning the type of the macro call itself. It then finds the nearest expression, pattern, self parameter, type syntax, record field, record expression field, or record pattern field that can produce a type, and walks that type into navigation targets.

## Dependencies

The file depends on `hir::Semantics`, `hir::Type`, `GenericParam`, and `ide_db::defs::Definition`. It uses `pick_best_token` for cursor token selection, syntax AST casts for the ancestor search, and `TryToNav` to convert collected type definitions to editor navigation targets.

## Integration Points

The feature is exposed through the analysis API as type-definition navigation. It shares type-walking logic conceptually with hover's go-to-type action, but this file computes direct navigation from cursor position. It participates in macro-aware IDE behavior by descending into macro expansions and carefully avoiding macro-call token trees.

## Risks

Inference failures or unknown types produce empty results. The macro token-tree cutoff is important: weakening it can return unrelated macro-call types, while making it too strict can miss useful generated-code types. Type walking may produce multiple targets for nested generic types, so ordering and deduplication must remain stable enough for tests and editor display.

## Test/Build Signals

The embedded tests cover simple variables, references, macro-generated code, avoiding macro-call token type leakage, parameters, tuple fields, self parameters, type fallback, struct and enum fields, generic nested types, and implicit format arguments. Tests assert non-empty navigation and compare sorted exact file ranges.
