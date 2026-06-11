# Research: sources/perfetto/src/tools/string_filter_tool/string_filter_tool.cc

Source group: `group-007497-454a74bb0e92`
Grouped report: `Docs/researches/groups/group-007497-454a74bb0e92_research.md`

## `sources/perfetto/src/tools/string_filter_tool/string_filter_tool.cc`
- CLI for applying Perfetto string filtering rules either to one input string or to an entire binary trace using message-filter bytecode plus string-filter chains.
- Important symbols: `ConvertPolicy`, `ConvertSemanticTypes`, `LoadStringFilterRules`, `Main`, `kUsage`.
- Dependencies: generated `TraceConfig`, `TraceConfigTxtToPb`, `protozero::StringFilter`, `MessageFilter`, file/getopt utilities.
- Integration role: operator-facing harness around lower-level filter engines and config parsing.
- Risks/study notes: string mode exits `0` only when the string changed and `1` otherwise, which is unusual for CLI success semantics; `config.ParseFromArray` return value is ignored after textproto conversion; only a small set of C-style escapes are unescaped in positional string input.
