# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/lib.rs

## Purpose

This file is the crate root for `ide-completion`. It declares the crate modules, re-exports the public completion configuration and item types, documents completion behavior, provides the main `completions` entry point, and exposes `resolve_completion_edits` for delayed import insertion edits.

## Important APIs and Data Structures

- `CompletionFieldsToResolve` records which LSP completion fields the client wants resolved lazily: label details, tags, detail, documentation, filter text, text edit, and command.
- `CompletionFieldsToResolve::from_client_capabilities` converts a set of client field names into booleans.
- `CompletionFieldsToResolve::empty` returns a no-fields configuration.
- `completions` is the primary public function. It accepts `RootDatabase`, `CompletionConfig`, `FilePosition`, and an optional trigger character, and returns completion items.
- `resolve_completion_edits` computes text edits for imports attached to selected completion items.
- Public re-exports include completion config types, `CompletionItem` and related item/relevance enums, and snippet types.

## Control Flow

`completions` creates a `CompletionContext` and `CompletionAnalysis` for the requested position, then initializes an empty `Completions` accumulator. It has two early trigger-character paths. For `(`, it suppresses general noise and only completes visibility paths such as `pub(in ...)`. For a bare `_` in trivial type or pattern paths, it returns `None` so typing `_` for inference or discard patterns does not open completion.

After early filtering, `completions` dispatches on `CompletionAnalysis`. Name definitions go to `completions::complete_name`. Name references go to `completions::complete_name_ref`. Lifetime contexts call both label and lifetime completion. String contexts invoke extern ABI, format string, Cargo environment variable, and rust-analyzer fixture completions. Unexpanded attribute token-tree contexts call known attribute input completion when an attribute is available. Cfg predicates and macro segments dispatch to their specialized completers. Other unexpanded/string cases intentionally do nothing.

`resolve_completion_edits` creates HIR semantics, parses the current file with edition information, finds the token and import insertion scope at the cursor, determines the current module/crate edition, creates a `SyntaxEditor`, inserts each requested import through `insert_use` helpers, diffs old and new syntax roots, and returns the resulting text edit.

## Dependencies

The file depends on `ide_db` for file positions, hash sets, root database, import insertion, import scopes, tree diffs, and text edits. It uses `syntax` for AST access and `SyntaxEditor`. Internal modules are `completions`, `config`, `context`, `item`, `render`, `snippet`, and tests. The public entry points depend on `CompletionContext`, `CompletionAnalysis`, `NameRefContext`, `NameRefKind`, `PathCompletionCtx`, and `PathKind`.

## Integration Points

This is the API consumed by higher-level IDE/LSP layers to request completions and resolve import edits. It integrates context analysis from `context`, item construction from `item`, candidate accumulation in `completions::Completions`, specialized completion routines under `completions`, snippet support, and import insertion from `ide_db`. The re-exports define much of the external crate contract for clients that need completion configuration, completion items, relevance information, import metadata, and snippets.

## Risks

Trigger-character filtering can suppress useful completions if `CompletionAnalysis` changes shape or if a client sends trigger characters differently. Returning `None` for bare `_` is intentionally conservative for type and pattern trivial paths, but it can hide suggestions in edge cases where the user intended a symbol beginning with underscore. `resolve_completion_edits` depends on finding a token, parent, import scope, and semantic module at the original offset; generated, macro-expanded, or malformed contexts may fail and return `None`. Import insertion relies on syntax diffing, so formatting or import grouping behavior is delegated to `insert_use` configuration.

## Test and Build Signals

Build success confirms that module declarations, public re-exports, and dispatch signatures match the rest of the crate. Completion behavior is validated indirectly by the crate test suite for completion contexts, renderers, snippets, imports, strings, attributes, macros, and visibility. `resolve_completion_edits` should be covered by tests that select auto-import or snippet completions carrying `CompletionItemImport` values and verify the resulting `use` edits.
