# Research: sources/perfetto/src/trace_processor/plugins/symbolize/symbolize.cc

Source group: `group-007532-f976937e91cb`
Grouped report: `Docs/researches/groups/group-007532-f976937e91cb_research.md`

## `sources/perfetto/src/trace_processor/plugins/symbolize/symbolize.cc`
Purpose: implements `__intrinsic_symbolize` when LLVM symbolization is enabled, otherwise a no-op plugin registration. Important symbols: `Symbolize` scalar function, nested `UserData` with persistent `LlvmSymbolizer`, and `SymbolizePlugin`. Dependencies include `perfetto_sql::SymbolizationInput`, `AdhocDataframeBuilder`, `LlvmSymbolizer` C++/C API wrappers, `StringPool`, and SQLite pointer passing. Integration role: converts batched symbolization requests into a returned dataframe of frames with join-back fields `mapping_id` and `address`, typically used via macros rather than directly. Risks: null pointer input silently returns nothing; no symbolization result gives a row with null symbol fields but preserved ids; one request can expand to multiple rows; performance and correctness depend on upstream `__intrinsic_symbolize_agg` input shape. Study notes: dataframe schema is built ad hoc with sparse-null handling; disabled-build branch intentionally makes `RegisterPlugin()` empty.
