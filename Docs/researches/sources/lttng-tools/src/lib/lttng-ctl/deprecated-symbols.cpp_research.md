# Research: sources/lttng-tools/src/lib/lttng-ctl/deprecated-symbols.cpp

Source group: `group-007339-b91b83964f3e`
Grouped report: `Docs/researches/groups/group-007339-b91b83964f3e_research.md`

## `sources/lttng-tools/src/lib/lttng-ctl/deprecated-symbols.cpp`
- Purpose: preserves previously exported but removed ABI symbols so old consumers can still link.
- Key symbols: exported size_t globals like `default_channel_subbuf_size`; exported `const char *const` config/MI symbol names initialized to `nullptr`; exported `thread_local struct log_time error_log_time`.
- Dependencies/integration: depends only on `LTTNG_EXPORT`; this is an ABI compatibility shim, not active logic.
- Risks/study notes: values are inert/null, so code that still dereferences them meaningfully is effectively unsupported; the file’s role is symbol preservation, not feature behavior.
