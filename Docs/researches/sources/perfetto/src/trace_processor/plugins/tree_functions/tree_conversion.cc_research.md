# Research: sources/perfetto/src/trace_processor/plugins/tree_functions/tree_conversion.cc

Source group: `group-007532-f976937e91cb`
Grouped report: `Docs/researches/groups/group-007532-f976937e91cb_research.md`

## `sources/perfetto/src/trace_processor/plugins/tree_functions/tree_conversion.cc`
Purpose: implements tree construction from row streams and conversion back to dataframes. Important symbols: `SqliteArgvFetcher`, aggregate `TreeFromTable`, scalar `TreeToTable`, and `TreeFunctionsPlugin`. Dependencies include `core::tree::TreeColumnsBuilder`, `tree::TreeTransformer`, `StringPool`, SQLite pointer passing, and sibling filter/propagate functions. Integration role: foundational conversion layer for tree macros: SQL rows -> `TREE_TRANSFORMER` pointer -> transforms -> dataframe/table pointer. Risks: argument layout is positional and strict (`name,value` pairs); tree pointer is single-consume via `MovePointer`, so double use errors; builder initialization only occurs on first row, so malformed first invocation is fatal for the aggregate. Study notes: `TreeFromTable` is variadic and uses column-name/value pairs, with id and parent_id expected first by convention per comment.
