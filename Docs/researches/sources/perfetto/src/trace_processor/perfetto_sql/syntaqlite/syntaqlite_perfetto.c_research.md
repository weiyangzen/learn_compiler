# Research: sources/perfetto/src/trace_processor/perfetto_sql/syntaqlite/syntaqlite_perfetto.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/perfetto/src/trace_processor/perfetto_sql/syntaqlite/syntaqlite_perfetto.c`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/perfetto/src/trace_processor/perfetto_sql/syntaqlite/syntaqlite_perfetto.c/chunk-217bc5031f42-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/perfetto/src/trace_processor/perfetto_sql/syntaqlite/syntaqlite_perfetto.c/chunk-217bc5031f42-00002-of-00003_research.md` |
| 3 | 524288-713054 | `Docs/researches/chunks/sources/perfetto/src/trace_processor/perfetto_sql/syntaqlite/syntaqlite_perfetto.c/chunk-217bc5031f42-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-217bc5031f42-00001-of-00003`

## `sources/perfetto/src/trace_processor/perfetto_sql/syntaqlite/syntaqlite_perfetto.c`

**Purpose:** Partial view of a generated Syntaqlite “perfetto” dialect amalgamation. It bundles dialect metadata, tokenizer/parser ABI declarations, parser runtime support, AST arena/list builders, formatting/semantic-role tables, and part of macro expansion support into one C translation unit. The file is explicitly machine-generated and suppresses many compiler diagnostics.

**Important symbols/configuration:**
- `SYNTAQLITE_OMIT_SQLITE_API` is forced on unless already defined, so this Perfetto build omits the default SQLite API wrapper.
- `PERFETTO_DIALECT` is the central `SyntaqliteDialectTemplate` descriptor. It wires AST metadata, parser lifecycle callbacks, tokenizer, keyword tables, formatter data, semantic roles, and macro definitions.
- Public dialect entry points:
  - `syntaqlite_perfetto_dialect()`
  - `syntaqlite_perfetto_dialect_template()`
- ABI/export marker:
  - `SYNTAQLITE_DIALECT_API`, using `__attribute__((used, visibility("default")))` on GCC/Clang.
- Parser runtime API includes lifecycle, reset, next-statement parsing, token feeding, result accessors, comments/tokens, macro rewrite APIs, text/span APIs, expected-token completion, and tracing.
- AST infrastructure:
  - `SynqArena`
  - `SynqParseCtx`
  - `SynqListDesc`
  - `SynqExtentRange`
  - `SynqNodeExpandedExtent`
  - `synq_parse_build`
  - `synq_parse_list_append`
  - `synq_parse_list_prepend`
  - `synq_extent_record`
- Dynamic vector macro family:
  - `SYNQ_VEC`
  - `syntaqlite_vec_*`
- Generated metadata arrays define AST node names, field descriptors, enum display strings, list-node flags, source range metadata, token categories, formatter bytecode/tables, and semantic roles.

**Dependencies visible in this chunk:**
- Includes local public header `syntaqlite_perfetto.h`.
- Uses Syntaqlite public/runtime types not defined in this chunk, including `SyntaqliteDialect`, `SyntaqliteDialectTemplate`, `SyntaqliteParser`, `SyntaqliteTextSpan`, `SyntaqliteParserToken`, `SyntaqliteComment`, `SyntaqliteMemMethods`, `SyntaqliteMacroLookupFn`, and status/error constants.
- Uses generated parser/tokenizer symbols:
  - `SynqPerfettoParseAlloc`
  - `SynqPerfettoParseInit`
  - `SynqPerfettoParseFinalize`
  - `SynqPerfettoParseFree`
  - `SynqPerfettoParse`
  - `SynqPerfettoParseExpectedTokens`
  - `SynqPerfettoParseCompletionContext`
  - `SynqPerfettoParseFallback`
  - `SynqPerfettoParseTrace`
  - `SynqPerfettoGetToken`
- Uses keyword table externs:
  - `synq_perfetto_zKWText`
  - `synq_perfetto_aKWOffset`
  - `synq_perfetto_aKWLen`
  - `synq_perfetto_aKWCode`
  - `synq_perfetto_nKeyword`
- Standard headers used include `<stdint.h>`, `<stddef.h>`, `<stdio.h>`, `<string.h>`, `<stdarg.h>`, and platform-specific string comparison headers.

**Integration role:** This file appears to be the C implementation backing Perfetto SQL parsing in trace processor. Runtime code creates a `SyntaqliteParser` with `syntaqlite_perfetto_dialect()`, then drives the generated Lemon parser and SQLite-derived tokenizer through the dialect template. The parser stores AST nodes in an arena, exposes node/text/token/comment APIs, supports formatter metadata, tracks source and macro-expanded extents, and supports Rust-style macro syntax via `macro_style = SYNQ_MACRO_STYLE_RUST`.

**Notable implementation details:**
- AST nodes are stored as raw bytes in `SynqArena`, with an offset table mapping node IDs to arena offsets.
- Lists are built incrementally using `child_buf` and `list_stack`; final list nodes have a `SynqListHeader` followed by child node IDs.
- Field metadata uses `offsetof(...)` extensively, so generated metadata must match the exact struct layout from the public/generated headers.
- `syntaqlite_parser_next()` performs tokenization, comment handling, contextual keyword analysis for `WINDOW`, `OVER`, and `FILTER`, macro-call detection, Lemon feeding, statement-boundary handling, and EOF finalization.
- Comments are indexed per token for O(1) leading/trailing comment lookup.
- Node extent tracking is optional via `syntaqlite_parser_set_collect_node_extents()`. When enabled, Lemon shift/reduce hooks maintain authored-source ranges, expanded-source ranges, and token ranges.
- Macro support tracks expansion layers and exposes rewrite/argument metadata. This chunk ends partway through `parser_macros.c`, so the full macro implementation is not visible.

**Risks / maintenance concerns:**
- The file is generated and should not be manually edited; source-of-truth changes likely belong in grammar/buildtool inputs.
- ABI-sensitive parser/tokenizer symbols are explicitly documented. Renaming or changing signatures would break static or side-module loading paths.
- Many generated tables are positionally coupled: AST node tag order, field counts, range metadata, semantic roles, formatter dispatch, and struct layouts must remain synchronized.
- Vector growth uses `xRealloc` without visible null-checking in these macros; allocator failure behavior depends on `SyntaqliteMemMethods`.
- `syntaqlite_vec_ensure` uses `__typeof__`, so although many C++ guards exist, this macro relies on GCC/Clang-style extensions.
- `synq_arena_ptr` and dump traversal trust node IDs and tag metadata; callers generally need to use IDs produced by this parser.
- Macro expansion introduces layered coordinate systems. Bugs here can misattribute spans, comments, or diagnostics, especially across nested macros or mixed source/expanded tokens.
- `parser_dump.c` directly slices span text from layer buffers and assumes valid `_layer_id` and span ranges.

**Study notes:**
- Start from `PERFETTO_DIALECT` to understand how generated parser/tokenizer, AST metadata, formatter data, roles, and macro behavior are registered.
- Read `SynqParseCtx` before parser logic; most parser behavior is threaded through this context by Lemon grammar actions.
- For AST layout, study `field_meta_*`, `ast_meta_node_names`, `ast_meta_field_meta`, and `ast_meta_list_tags` together.
- For source mapping, focus on `synq_extent_on_shift`, `synq_extent_on_reduce`, `syntaqlite_parser_node_text`, and `syntaqlite_parser_node_expanded_text`.
- For token/comment behavior, focus on `next_token`, `synq_parser_shift_token`, `synq_parser_record_comment`, and the token comment accessors.
- Treat the visible `parser_macros.c` section as incomplete; only argument scanning, macro state initialization/freeing, and some expansion helper declarations are visible in this chunk.

### Chunk 2: `chunk-217bc5031f42-00002-of-00003`

## `sources/perfetto/src/trace_processor/perfetto_sql/syntaqlite/syntaqlite_perfetto.c`

This chunk is part of a generated/amalgamated Syntaqlite Perfetto SQL parser. It covers macro expansion, span/traceback resolution, dialect keyword gating, generated AST builder helpers, and the beginning of the Lemon-generated parser.

Purpose: provide runtime parsing support for Perfetto-flavored SQLite SQL, including Rust-style macro calls (`name!(...)`), Perfetto `CREATE PERFETTO ...` statements, keyword recognition, AST node construction, and Lemon parser tables/actions.

Important symbols and behavior:
- Macro expansion:
  - `syntaqlite_macro_expansion_set_result`
  - `syntaqlite_macro_expansion_set_result_with_arg_map`
  - `syntaqlite_macro_expansion_expand_and_set_result`
  - `synq_parser_expand_and_feed_macro`
  - `synq_parser_try_macro_call`
  - `begin_macro_expansion`
  - `synq_end_macro`
  - `expand_and_feed`
- Macro state is tracked through `p->macro.layers`, `p->macro.pending_layer`, `p->macro.expansion_args`, `p->ctx.layer_id`, and `p->macro.depth`.
- Expansion layers store call-site coordinates, expansion buffers, macro names, parent layer IDs, argument spans, argument substitution segments, and fallback state.
- Recursive macro detection walks lexical expansion ancestry and has special handling for calls originating inside substituted `$param` text.
- `SYNQ_MAX_MACRO_DEPTH` limits nested expansion.
- Fallback mode records unknown/unexpanded macro calls as a single `TK_ID` token so downstream formatting/span APIs can still treat the call as a macro region.

Span/traceback support:
- `syntaqlite_parser_span_expanded_text` returns text directly from an expansion layer.
- `syntaqlite_parser_span_text` resolves spans back to authored statement text.
- `syntaqlite_parser_traceback` builds macro traceback frames from innermost expansion back to source.
- `try_arg_drill` and `span_walk_to_source` are central: they route spans through substituted argument segments when a span originates from `$param` text, otherwise collapse spans to the macro call site.

Dialect/keyword support:
- `SYNQ_VER_LT` and `SYNQ_HAS_CFLAG` gate syntax by SQLite version and compile/runtime feature flags.
- `synq_sqlite3_keywordCode` uses generated hash tables to classify identifiers as tokens.
- Keyword tables include Perfetto-specific tokens such as `PERFETTO`, `MACRO`, `MODULE`, `RETURNS`, `DELEGATES`, and `INCLUDE`.
- Keyword recognition is case-insensitive and supports ASCII/EBCDIC builds.
- Version and cflag arrays (`synq_perfetto_aKWSince`, `synq_perfetto_aKWCFlag`, `synq_perfetto_aKWCFlagPolarity`) suppress keywords unavailable for the configured dialect.

AST builder helpers:
- `csrc/dialect_builder.h` defines many `static inline synq_parse_*` constructors wrapping `synq_parse_build`.
- Builders cover SQLite AST nodes: expressions, statements, constraints, CTEs, joins, windows, triggers, pragmas, etc.
- Perfetto-specific builders include:
  - `synq_parse_create_perfetto_table_stmt`
  - `synq_parse_create_perfetto_view_stmt`
  - `synq_parse_create_perfetto_function_stmt`
  - `synq_parse_create_perfetto_delegating_function_stmt`
  - `synq_parse_create_perfetto_index_stmt`
  - `synq_parse_create_perfetto_macro_stmt`
  - `synq_parse_include_perfetto_module_stmt`
  - `synq_parse_drop_perfetto_index_stmt`

Parser integration:
- `csrc/sqlite_parse.c` is Lemon-generated parser code.
- Token IDs are defined for SQLite and Perfetto tokens.
- Parser stack allocation is routed through `pCtx->mem` via `synq_stack_realloc` and `synq_stack_free`.
- Lemon context uses `SynqParseCtx* pCtx`.
- `YYFALLBACK` lets many keywords fall back to `ID`.
- Grammar includes Perfetto extensions:
  - `CREATE PERFETTO TABLE`
  - `CREATE PERFETTO VIEW`
  - `CREATE PERFETTO FUNCTION`
  - `CREATE PERFETTO FUNCTION ... DELEGATES TO`
  - `CREATE PERFETTO INDEX`
  - `CREATE PERFETTO MACRO`
  - `INCLUDE PERFETTO MODULE`
  - `DROP PERFETTO INDEX`
- Macro body parsing uses `before_macro_body` and `perfetto_macro_body ::= ANY...`, indicating macro bodies are captured as raw-ish token streams rather than expanded while defining them.

Dependencies visible:
- Standard C: `string.h`, `limits.h`, `assert.h`, optional `stdio.h`.
- Internal tokenizer/parser APIs:
  - `SynqSqliteGetTokenVersionWrapped`
  - `synq_macro_skip`
  - `synq_parser_shift_token`
  - `synq_parser_scan_macro_args`
  - `synq_parse_build`
  - `synq_parse_list_append`
  - `synq_parse_list_prepend`
  - `synq_on_shift`
- Internal memory/vector helpers:
  - `syntaqlite_vec_push`
  - `syntaqlite_vec_push_n`
  - `syntaqlite_vec_len`
  - `syntaqlite_vec_clear`
  - `syntaqlite_vec_ensure`
  - `p->mem.xMalloc`, `xFree`, `xRealloc`

Risks and edge cases:
- Macro argument arrays are capped at 64; expansion still scans but stored arg metadata can be truncated.
- Many offsets are `uint32_t`; arithmetic rebasing and subtraction depend on valid statement-relative/source-relative invariants.
- `span->offset + span->length` can overflow if malformed spans reach public APIs.
- Macro expansion buffer ownership is subtle: `expand_buf` is “stolen” into the layer, then detached from the vector.
- `set_result` frees existing layer data, so call-site args are attached after callback execution.
- Recursion detection is sophisticated but depends on correct `arg_segments`, `body_call_offset`, and parent-layer bookkeeping.
- Parser stack growth uses custom allocator hooks; allocator failures set parser error state but may leave partial parse state.
- Generated tables are not hand-maintainable; edits should go through the generator.

Study notes:
- Read macro coordinates carefully: top-level call offsets are rebased to statement-relative, nested expansion offsets are buffer-local.
- `arg_segments` are the key structure connecting substituted expansion bytes back to original call-site argument bytes.
- Fallback macro mode is not expansion; it preserves a macro-shaped source region and feeds it as `TK_ID`.
- Perfetto syntax is integrated at the grammar/token level, not layered as a post-parse transform.
- Public span and traceback APIs rely on the macro layer tree being retained after parse.

### Chunk 3: `chunk-217bc5031f42-00003-of-00003`

## `sources/perfetto/src/trace_processor/perfetto_sql/syntaqlite/syntaqlite_perfetto.c`

Purpose: this chunk is the generated Syntaqlite/Perfetto SQL parser reduction code plus tokenizer support. It lowers SQLite-compatible grammar rules and Perfetto-specific SQL extensions into Syntaqlite AST nodes, tracks parse state, reports syntax errors, exposes completion helpers, and provides tokenization APIs.

Important symbols/configuration:
- `yyRuleInfoNRhs`, `yy_reduce`, `SynqPerfettoParse`: Lemon-style parser tables and runtime driver.
- `synq_parse_*` calls: semantic actions constructing AST nodes for expressions, DDL/DML statements, CTEs, joins, windows, triggers, pragmas, virtual tables, and Perfetto extensions.
- Perfetto-specific grammar/actions include `CREATE PERFETTO TABLE/VIEW/FUNCTION/INDEX/MACRO`, `INCLUDE PERFETTO MODULE`, and `DROP PERFETTO INDEX`.
- `pCtx` fields used here include `root`, `stmt_completed`, `error`, `pending_explain_mode`, `saw_subquery`, `saw_update_delete_limit`, `cur_shift_start`, `last_shifted_end`, and `in_macro_def_body`.
- `SynqPerfettoParseExpectedTokens` and `SynqPerfettoParseCompletionContext` are Syntaqlite extensions for autocomplete/semantic context.
- Tokenizer symbols include `SynqPerfettoGetToken`, `SynqSqliteGetTokenVersionWrapped`, `syntaqlite_tokenizer_*`, `sqlite3CtypeMap`, `aiClass`, and `synq_sqlite3_keywordCode`.

Dependencies:
- Depends heavily on generated parser tables/macros such as `YYACTIONTYPE`, `YYCODETYPE`, `YY_MAX_SHIFT`, `YY_MIN_REDUCE`, `yy_find_shift_action`, `yy_find_reduce_action`, and stack structures.
- Depends on Syntaqlite AST helpers/macros: `AST_NODE`, `AST_NODE_AS`, `SYNTAQLITE_NULL_NODE`, `SYNQ_NO_SPAN`, `synq_span`, `synq_span_dequote`, `synq_pass`, and many `Syntaqlite*` enums/structs.
- Tokenization depends on SQLite-derived character classification and dialect/version gates: `SYNQ_GET_TOKEN`, `SYNQ_VER_LT`, `SYNTAQLITE_OMIT_RUNTIME`, `SYNTAQLITE_OMIT_MACROS`, `SYNTAQLITE_OMIT_SQLITE_API`.

Integration role:
- This is the central generated bridge from SQL token streams to Perfetto/Syntaqlite AST nodes.
- It integrates SQLite grammar coverage with Perfetto SQL additions while preserving dialect-sensitive behavior.
- Completion helpers reuse parser tables to answer “what tokens are valid next?” and infer whether completion is in expression or table-reference context.
- The tokenizer is exposed as a small runtime API around the dialect-aware SQLite tokenizer.

Risks:
- Generated file: direct edits are fragile and likely overwritten by `syntaqlite-buildtools`.
- Reduction actions encode many semantic assumptions through stack offsets like `yymsp[-N]`; grammar changes can silently break AST construction if actions are not regenerated consistently.
- Some behavior is intentionally approximate: e.g. command lists keep only the last command, some trigger disallowed constructs are accepted by grammar but ignored, `MATCH`/`ON INSERT` foreign-key args are ignored, and deferred column constraints are modeled as a separate references constraint.
- Completion probing has bounded simulation (`steps < 10000`) and fixed stack snapshot size, so unusual parser states could return conservative/incorrect suggestions.
- Token wrapping gates newer SQLite tokens (`->`, digit separators) by dialect version; mismatched dialect metadata can change lexical behavior.

Study notes:
- Read `yy_reduce` by grammar rule groups: expressions first, DDL/DML, SELECT/join/window, then Perfetto extensions.
- Perfetto extension actions are concentrated in rules `415-451`.
- AST creation convention: parse helpers return `uint32_t` node/list handles, with `SYNTAQLITE_NULL_NODE` for absent optional grammar parts.
- Token spans are preserved carefully for macro-expanded layers and raw SQL bodies, especially virtual table args, Perfetto SELECT bodies, module names, arg types, and macro bodies.
- Runtime tokenizer emits spaces/comments as tokens and does not skip them; callers must decide filtering behavior.
