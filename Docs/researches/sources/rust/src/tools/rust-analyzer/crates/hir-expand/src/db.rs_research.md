# Research: sources/rust/src/tools/rust-analyzer/crates/hir-expand/src/db.rs

## Purpose
This file defines the Salsa database interface and core query implementations for macro expansion. It lowers macro invocations to token trees, selects the correct expander, runs declarative/builtin/proc macro expansion, parses expanded token trees back into syntax, tracks span maps, exposes speculative expansion, and enforces a global token limit.

## Important APIs/Data Structures
- `ExpandDatabase` is the query group extending `SourceDatabase`. It owns proc macro input, proc macro lookup by crate, AST ID maps, parse-or-expand, span maps, macro arguments, macro expanders, declarative expanders, proc macro expansion, expansion errors, and syntax contexts.
- `TokenExpander` is the dispatch enum for declarative, builtin function-like, builtin eager, builtin attr, builtin derive, and proc macro expanders.
- `MacroArgResult` aliases `(tt::TopSubtree, SyntaxFixupUndoInfo, Span)`.
- `TOKEN_LIMIT` caps the produced tokens for non-include expansions.
- `expand_speculative` expands a macro with alternate syntax arguments and maps a selected token into the resulting expansion for completion/navigation.
- `parse_macro_expansion`, `macro_arg`, `macro_arg_considering_derives`, `macro_expand`, `expand_proc_macro`, `token_tree_to_syntax_node`, and `check_tt_count` are the main implementation functions.

## Control Flow
`parse_or_expand` returns parsed real files directly and delegates macro files to `parse_macro_expansion`. `parse_macro_expansion` resolves the macro call, calls `macro_expand`, parses the resulting token tree with an entry point derived from `ExpandTo`, and records the matched declarative arm in the expansion span map. `macro_arg` lowers the call-site syntax into a token tree: fn-like calls use their token-tree syntax; attribute and derive calls call `attr_macro_input_to_token_tree`; eager macro calls may return already-expanded eager args. `macro_expand` dispatches by `MacroDefKind`, uses cached proc macro expansion for proc macros, applies fixup reversal for attribute builtins/proc macros, and checks the token limit. `expand_proc_macro` builds attr args, supplies def/call/mixed-site spans, runs the custom expander, checks token count, and reverses fixups.

## Dependencies
The file depends on base database crate/source inputs, Salsa query macros, `mbe`, `span`, `syntax`, `syntax_bridge`, `triomphe::Arc`, local builtin expander types, declarative/proc macro expanders, cfg/attribute macro input processing, fixup logic, hygiene helpers, file/span map types, macro IDs/kinds, and token-tree conversion utilities.

## Integration Points
This is the main integration point for all files in this work item. `attrs.rs` and `cfg_process.rs` provide attribute lowering for macro args. `declarative.rs`, `builtin/*`, and proc macro expanders implement the expansion variants. `files.rs` consumes parse/span information for upmapping. `eager.rs` creates eager call IDs that flow back through these queries. Higher HIR layers call `parse_or_expand`, `ast_id_map`, `span_map`, and expansion-error queries.

## Risks
Macro expansion is highly incremental and span-sensitive. Incorrect query dependencies can cause excessive invalidation or stale proc macro results. Token-tree lowering differs for proc macros versus MBEs, especially delimiters and doc comment desugaring. Derive macro arguments intentionally route through the associated attribute macro ID. Fixup reversal must happen after expanders that receive repaired input. Proc macro non-determinism is handled by avoiding LRU on proc macro expansion; changing that could break Salsa assumptions. The token cap protects memory but can hide expansions behind an error if limits are too strict.

## Test/Build Signals
There are no local unit tests. Strong signals include full rust-analyzer macro expansion tests, proc macro tests, speculative completion tests, attribute/derive macro input tests, include/eager macro tests, and parser error propagation tests. Compile-time signals catch query signature drift and mismatched expander return types.
