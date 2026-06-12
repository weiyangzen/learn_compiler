# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/assist_context.rs

## Purpose
This file defines the core runtime context and accumulator used by assist handlers. `AssistContext` packages semantic analysis, file/range information, parsed syntax, cached cursor data, and configuration. `Assists` collects applicable assists and optionally resolves source changes.

## Important APIs/Data Structures
`AssistContext<'a, 'db>` stores `AssistConfig`, `Semantics<RootDatabase>`, `FileRange`, trimmed selection range, parsed `SourceFile`, cached `TokenAtOffset`, and covering syntax element. Lookup helpers include `find_token_syntax_at_offset`, `find_token_at_offset`, `find_node_at_offset`, `find_node_at_trimmed_offset`, `find_node_at_range`, and `find_node_at_offset_with_descend`. `Assists` stores target file, resolve strategy, accumulated `Assist` values, and allowed kind filters.

## Control Flow
`AssistContext::new` parses the file, trims whitespace-only edges from the selected range, computes cached cursor token and covering element, then stores everything for handlers. Handlers query syntax/semantics through this context. `Assists::add` and `add_group` call `add_impl`, which checks `allowed`, conditionally builds a `SourceChangeBuilder` according to `AssistResolveStrategy`, then pushes an `Assist`. `finish` sorts assists by target range length.

## Dependencies
This file depends on HIR `Semantics`, `FileRange`, `EditionedFileId`; `ide_db` file IDs and labels; `syntax` parsing, AST, tokens, range, and search algorithms; and local assist types such as `AssistId`, `AssistKind`, `GroupLabel`, and `AssistResolveStrategy`.

## Integration Points
Every assist handler receives `&AssistContext` and `&mut Assists`. LSP code-action collection uses this two-phase capable design to list assists and resolve edits. `SourceChangeBuilder` is re-exported for handler edit construction.

## Risks
Selection trimming affects applicability; off-by-one or whitespace behavior can change many assists. The allowed-kind filter operates on `AssistId` kind, so new kinds must be categorized correctly. Resolve strategy means handler closures may not run in unresolved mode, so applicability checks must happen before `acc.add`.

## Test/Build Signals
No local tests exist. Handler tests indirectly validate node lookup, selection trimming, allowed assist filtering, edit resolution, and sorted assist ordering.
